March has another unique aspect called *context*. Rather then have single dictionary, like Forth, Match as multiple dictionaries which define different contexts. These contexts can be used at different scoping levels and they are stacked (on the *context stack* naturally) so one context can be arranged to override another, if required. Let's see how this is useful.

By default @core is the only context on the stack.

There are a couple of lower-level contexts also. These contexts are actually always in play behind the scenes. They are what allow March to work. But they are *hidden* from normal use. The reason being is that they allow the system to become *imperative* rather than *functional*.

The most useful low-level context is `@meta`. As the name suggests it gives the programmer access to the underbelly of March's implementation. With the `@meta` context programs can be written to do all sorts of meta-programming, from dynamically creating new functions on the fly to changing how March interprets code. It's all there.

The lowest context of all, is `@asm` (`@assembler`), this context allows a programmer to work with the system just above the *machine level*. Assembler contexts are architecture dependent, so it is not something to use for cross-platform development.

Using a context is just a matter of pushing it on the stack. Contexts are scoped so if we use it in a function definition it will only be available for that function (unless we @meta to help us do otherwise, of course!)

    ; Calculate the area of a circle given
    ; the radius.
 
    (num  circle-area) (num) :
        @math
        2 ^ pi * 2 *

In the example we added @math so the pi word would be available to us.


