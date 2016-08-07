## Words

The primary units of March's syntax are *words* and *literals*. Taken together they can be thought of as the *atoms* of the language --everything else is constructed out of them. Words are *definitions* constructed from other words and literals which perform calculations and take actions. Words are always written as a sequence of case insensitive characters without whitespace. Literals, on the other hand, are direct representations of some thing. For example, a literal might be a number or a bit of text. Literals are distinguished from words  by special syntax patterns (such as numbers) or enclosed by special brackets when white space is allowed.

Mixed alphanumeric-punctuation words are quite common in Forth, e.g. `0=` and `-rot`. Forth needed such difficult words for memory efficiency (it was invented in the 60s) and for its lack of polymorphism. March has no such difficulties so words like these are much less frequent. Words like `0=` have been replaced with more readable words like `zero?`. At this time there are no hard rules about this, and there might never be. It is simply a convention.

## Postfix

Like Forth, March uses [postfix notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation), also known as *reverse polish notation*. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical [infix notation](http://en.wikipedia.org/wiki/Infix_notation):

    2 + 5 * 3    -> 30

Notice that the multiplication occurs first. This is because, by default, the `*` operator always takes precedence over `+`. If we really wanted to add `2` and `5` first and get `21`, we'd have to add parenthesis to indicate this desired precedence.

    (2 + 5) * 3  -> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    -> 21

Of course, this does not seem natural to use. And that is the one unfortunate downside to postfix notation. Let's be completely honest here. Our culture and education has exposed us to infix notation on a daily basis. We simply are not accustomed to it. Thus it feels quite awkward **at first**. Though it takes time to acclimate, doing so will pay dividends many times over.

While our language is like Forth in its use of postfix notation, it still differs from Forth on a few significant accounts.

## Indention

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

## Spacing

Another distinction between March and Forth are the rules governing spacing between words. In March they are relaxed for certain constructs. For example, a prior example can also be written:

    [1 2 3] (2 +) map

The spaces before and after bracket characters, such as `{ }`, `[ ]` and `( )`, are not necessary. It also means words made of brackets can not be defined. We do this because brackets can be nested, and if words such as `((` could be defined, it would cause confusion with `( (`. Code simply becomes too hard to read if such patterns are allowed.

HOWEVER, IT MIGHT NOT NEED TO BE A HARD RULE. A STRONGLY ENCOURAGED CONVENTION MIGHT BE ENOUGH.

## Literals 

March has a dozen or so built-in core data types. To express these types we define *literal* notations. For example, an integer is expressed as a series of digits. That might seem obvious but writing `5` sure beats writing `|||||` in sticks! And really that's the essential point of literals. They provide a convenient way to represent data. All such representations are composed of some recognizable pattern of characters.

...

The next chapter will delve into specific literal notations as we discuss each built-in type.


## Numbers

Numbers are written mainly as one expect. Integers are simply numerals, `1`, `10`, `1000`. To help read large numbers, digits can be separated by `'` without effecting the meaning.

Rational numbers are written either a fractions, `1/2`, `10/1000`, etc. or in decimal point notation: `0.1` `0.01`, `0.625`, &c. Repeating can be designated by type the repeating numerals at least twice and appending a `+`, e.g. `0.33+`.

March also understands complex numbers, in the form of `9+9i` where the `9` is any number.

### Text, Strings and Characters

Text is written between double quotes.

    "HELLO WORLD"

Strings are not the same as Text. Strings are essentially character vectors. They can be written using single quotes.

    'HELLO WORD'

While single characters are the same but with only one code point.

    'H'

Strings are not generally used, unless speed is of paramount importance.


## Containers

Containers can be thought of as little mini-stacks or sub-stacks. Container are created when the contents are wrapped in parenthesis.

    ( 2 + )

Whatever is inside the parenthesis is not immediately evaluated. Rather the container sits as a kind of *frozen snapshot* until utilized. For example, a container can by processed as if it were it's own the stack.

    ( 1 2 + ) eval  --> 3

Containers are very useful structures in March as they provide the means to build any collection type and also allow March to work with higher order functions.

    ( 1 2 3 ) list! ( 1 + ) map  --> ( 2 3 4 ) list!

In this example we have created a linked-list using a container and the `list!` constructor word. We then map over the list applying a container as a lambda expression `( 1 + )` onto each element in the list to create a new list.

It's important to recognize that the enclosures are stacks in the same vein as the main stack. When utilized they are evaluated in the same manner.

    ( 1 2 + ) list!  --> ( 3 ) list!

Under the hood containers are essentially a data structure known as a *tuple*. This stands to reason since the main stack itself is essentially a large tuple.


March provides a set of general purpose collection types that are pragmatic ... The underlying implementation is the same in each case. All these types are implemented using search trees. Search trees are able to do all forms of collection manipulation in reasonable *logarithmic* times, without any limitations on their functionality. For this reason that make the perfect base type for ...

In March the *table* is *the* general purpose collection type. In computer science terms it implements the features of all the [list](), [array]() and [associative array]() abstract data types.

    ( 1 2 3 ) collect


TODO: These are intended to be the most common collection type so we probably should have a literal notation.

    {: 1 2 3 :}

By default collections have insertion order. But this can be changed.

    ( 1 2 3 ) collect ( gt ) order   -> ( 3 2 1 ) collection.ordered


### Sets

Sets are a subtype of collection that limits entries such that they contain no duplicate values. A set is easily made with a closure and the `set` word. 

    ( 1 2 3 ) set

They have a literal notation using curly brackets, `{`...`}` just as they do in mathematics, but the elements are separated by whitespace instead of commas.

    { 1 2 3 4 5 }

Collections and sets are the staple collection types that will typically be used in the development of a March program. But if there are very specific performance requirements, other collection types may come into play.

    { x -> 1 : y' 2 : z' 3 :}

### Key Maps

    ( 100 50 ) ( x' y' ) key

### Tables

Tables are a generalized type often called hashes or hash maps in other languages.
 
The simplest kind of table, consisting of one scalar value per label is generally called a *key-set* or *key-map* to differentiate it from more elaborate tables. Key-sets are easily formed using closure of alternating keys and values.

    ( a' 1  b' 2  c' 3 ) table

Mutli-column tables can be created using tuples for values.

    ( a' ( 1 2 3 ) b' ( 4 5 6 ) c' ( 7 8 9 ) ) table

Tables can have column headers too, just put a tuple of labels at the start.

    ( ( x' y' z' ) a' ( 1 2 3 ) b' ( 4 5 6 ) c' ( 7 8 9 ) ) table

Want to see something pretty cool? There is no reason we can't write a table in tabular format.

     ( ( x' y' z' ) 
    a' ( 1  2  3  )
    b' ( 4  5  6  )
    c' ( 7  8  9  ) ) table

Tables can be easily pivoted using the `pivot` word. After a pivot the above table would be equivalent to:

     ( ( a' b' c' ) 
    x' ( 1  4  7  )
    y' ( 2  5  8  )
    z' ( 3  6  9  ) ) table

PROBLEM: Can keys be anything but labels? That should be possible, other languages allow it. But then out column header form is problematic b/c that could be a key.



## Special Purpose Collection Types

When efficiency is of up-most importance, whether for speed or memory footprint, the general purpose collection types might be inadequate to the job. In the cases March provides a set of special purpose collection types. Keeping in mind each of these special types strength in weakness is vital to proper usage. In return for their increased efficiencies, is a hefty sacrifice in features.

### Matrices

Matrices are highly performant collections suited to mathematical calculation and large data storage. They are limited in that they can only hold *value types* and those types but all be the same. 

    ( 1 2 3 ) matrix

One-dimension matrices are generally called *vectors*, and can also be define with `vector` type constructor. 

    ( 1 2 3 ) vector

There is no difference between the two except when other substacks are elements of the vector, as will be made clear in a moment.

Vectors by default are *row vectors*. To create a *column vector* simply transpose the vector.

    ( 1 2 3 ) vector transpose

Matrices can also be multi-dimensional.

    ( ( 1 2 3 ) ( 4 5 6 ) ) matrix

This mathematically equivalent to the matrix:

    | 1 2 3 |
    | 4 5 6 |

Now we see how `matrix` and `vector` differ.  

    ( ( 1 2 3 ) ( 4 5 6 ) ) vector

This example is a one-dimensional vector of two substacks. 

TODO: Is that actually possible? Maybe not and then there is no difference.

Matrices are very fast and particularly useful for numerical calculations because they are implemented as single chunks of memory. For example, the memory image of a `( 1 2 3 ) matrix` looks something like the following.

    | matrix | int | 1 | 3 | 1 | 2 | 3 |


### Tuples

Tuples are similar to matrices, but are not limited to a single type of content -- they can contain any type. A tuples size is part of their type signature. So a 2-tuple is not considered the same type as a 3-tuple. Tuples are designed to be relatively small. If you need a collection with 100 elements, unless it will be only be used for look-up, the tuple is not the appropriate type. Typically tuples are used for pairs and triplets, e.g. map coordinates or RGB color codes.

    ( 1 2 3 ) tuple

The structure of a tuple in memory is similar to a matrix except that it stores pointers to values instead of the values themselves -- which is what allows it to contain any type element.

    | tuple | 3 | 5* | 6* | 7* | 1 | 2 | 3 | 


### Trees

Trees are probably the most powerful of the special data types. Almost any other kind of data type can be implemented with a tree with vary features and efficiencies. As mentioned above all the general purpose collection types are implemented using trees. But sometimes you need just need an actual tree.

    ( r ( a b c ) ) tree
    ( r ( a ( a1 a2 ) b ( b1 b2 ) c ( c1 c2 ) tree ) tree

You might wonder why we can't just create a tree in the fashion of Lisp, e.g.

    [ [ a1 a2 ] [ b1 b2 ] [ c1 c2 ] ]

In fact we can create such a tree, but it is not exactly the same thing. These are *leafy-trees*. They only contain values at their extremities. All the tree nodes in between are simply branching nodes. Which accounts for the obvious fact that `r`, `a`, `b' and `c` are missing from the example.

### Graphs

Because March supports this flexible notation for the construction of trees. It is also as easy to create graphs. Graphs are a generalization on trees that allow branches to point backward --which is simply to say that nodes can be used more than once. Here than is the simplest of graphs:

    [ r -> r ]


## Custom Data Types

### Structs

    ( str int ) ( 'name 'age ) struct

    ( "Tom" 50 ) assign

