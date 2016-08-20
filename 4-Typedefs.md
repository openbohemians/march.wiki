# Derived Types

Creating custom types ... Type specifications can be given a name, thus creating a custom type.

    : score (int -- int)
       0 100 min-max!

So now *scores* can be used as part of the type signatures to define words.

    bump: (score -- score) def
       + 10



Clear definitions are a hallmark of a good program. So while using March's built-in types are generally sufficient, it is often better to define specialized types. For example, a value may represent the boundary conditions of a measure (the sides of a box perhaps). While a number with a possible range of -infinity to +infinity may suffice to represent this value it can behoove the program to ensure that it is always so. Defining such behaviors is the domain of type definitions.

    : box-width ( real -- real )
       0 gt? 0 else.      -- if 0 is greater-than value
       10 lt? 10 if. ;    -- if 10 is less-than value
 
Here we have defined a new type called `box-width` that will always be an integer between 0 and 100. What we have done is created a *constructor* for the type. Whenever the program creates a new box-width this word will be run.

    10 box-width
    100 +  --> 10

Notice that even though we added a `100` to the `box.width` the result was `10`. This is because internally the `+` word calls our constructor.

This allows us a great deal of power to create new types based on old types without the need to override numerous words to get the desired behavior. Programmers of other languages (although maybe not Haskell) might want to take a moment and consider what would be necessary to do the same thing in their language.

Some very interesting things now become possible. Consider this definition of circular degrees.

    : ( real ) degree -> real
       360 % ;

Any value made into a degree will always be kept within the range of 0 and 360.

    500 degree make  --> 140


## Type Hierarchy

In out first example we define a new type of *integer*.

    box-width real type-of?  --> true


## Type Aliases

Sometimes we want a type to have an alternate name, such as the plural or an abbreviated name to ease typing. Type alias can be defined just like word aliases.

    : degrees = degree





## Abstract Types

For example `int` is an abstract type that includes concrete types `int+ and int-`.


----

## Limits

   : nine-less = 9 number max

   : zero-plus = 0 number min

   : zero-to-nine = zero-plus nine-less union

   : zero-to-nine = 0 9 number bound


Which means any whole number between zero and five. Likewise, a rational example:

    -0.1 0.1 0.1 precision number

In this case we have specified a rational number between 0 and 1 with a precision of 1/100th. Notice we did not have to specify that the type was rational. We need only specify that it is a number. March can infer that it must be a rational type from the use of the fractional precision. March is also aware of ratios, so the above could also be written:

    0 1 1/100 precision number

In the underlying implementation, a CPU's natural word size is used to represent potentially infinite numbers, and only if the number surpasses the limits of the word size is it then expanded to accommodate the larger size as necessary.


## Rotation / Cycle

Rotational numbers can be imagined as existing on a circular number line, rather than a linear one. If a number should surpass it's maximum value it will come around to it's minimum value, and vice versa. It thus makes little sense to define a cycle with an infinite sentinel. Let's think about how we would define this manually. we have already seen an example.

    : ( real ) degree -> real
       360 % ;

To specify a cycle, separate the two sentinels with a tilde (`~`).

    : degree = 0 360 real cycle

March picks up the underlying type from the type of sentinels. In this example integers. For integers the default stepping is `1`, for fractional types it is the lowest sentinel. To specify an alternate precision use `%`.
 
    (0 100 ~ 2 %)

## Precision / Modulo

    : even = int 2 precision

    : even = int 2 %


## Where Clauses

** These are WHERE clauses actually!!! **

When specifying a specific number type, each form has a beginning and an ending sentinel. In addition, they have an optional precision. So, for example a full type specification:

    : foo ( 0 5 1 =<= 0 =< -- int )

    : foo ( ( 0 > 5 < 1 mod? ) ( 0 > ) -- int )

** NOTE: This won't be supported in initial implementations. And maybe never. **

    : ( real ) bound -> real :: ( 360 gt? )
        360  ;

    : ( real ) bound -> real :: ( 0 lt? )
        0 ;  

The compiler will see these two definitions are actually for the same word but differ only in their *where-clause*. This limits the application of the function to values that meat the criteria. They are proceced in order of definition. So if the first doesn't apply, than the next will be tried, and so on.

There are equivalent to Haskel's guards. **(And maybe we should do it that was instead?)**




## Custom Data Types

### Structs

    (name: string age: int+) struct

    ( str int ) ( 'name 'age ) struct

    ( "Tom" 50 ) assign

### Records










## Interfaces / Protocols  **(which name?)**

Protocols define interfaces that types must support to... Protocols make it possible to substitute one type for another, so long as the same protocol is supported. Protocols are similar to abstract types in that they can stand for more than one actual type.

Protocols are simply methods defined on abstract types.  **That should work right?**



