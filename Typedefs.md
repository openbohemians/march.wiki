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


## Aliases

Sometimes we want a type to have an alternate name, such as the plural or an abbreviated name to ease typing.

   :: degrees degree

## Type Hierarchy

In out first example we define a new type of *integer*.

    box-width real type-of?  --> true


