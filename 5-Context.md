# Context and Code Reuse

March handles modularization via dictionaries. Dictionary are named sets of word definitions. At any given point in a program more than one dictionary can be in use at a time. Dictionaries are put into use by adding them to a special stack. This is called the *context stack* because the state of context stack at any given point in a program defines the *context* in which words are interpreted. Sometimes dictionaries may have the same words defined. Because they are on a stack, dictionaries on the top of the stack take precedence over dictionaries at the bottom of the stack.

Adding a dictionary to the current context is done via the `use` word.

    math: use

Sometimes only a single word from another context is needed, without all the other words being dragged into the current context. Words can be called in this "one-off" fashion by prefixing the word with the name of the dictionary and a period.

    math.pi  -> 3.14159...

Dictionaries can be defined and stored in separate files. When the `use` word or prefix notation is utilized, if a dictionary by the name given is not already compiled into the program, March will go to disk to find it. A very simple conventions-based dictionary management system is used to locate dictionaries.

TODO: Flesh out the dictionary management system.

## WHAT?

March has another unique aspect called *context*. Forth uses a single large dictionary for all words. March has a primary dictionary, but also multiple dictionaries which define different words for different contexts. These contexts are stacked, on the *context stack* naturally, so one context can be arranged to override another, as needed. Contexts can also be used at different scoping levels allowing thier application to localized. Let's see how context can be useful.

By default `core` is the only context on the context stack. It defines all our primitive words and a few besides to make the programmer immediately productive. Beside  the core context, there are a couple of lower-level contexts as well. These contexts are actually always in play behind the scenes, which is a good things because they are what allow March to work. But they are *hidden* from normal use. The reason being is that they allow the system to become *imperative* rather than *functional* and allow the programmer to manipulate his or her computer at (nearly) the lowest levels.

The most useful low-level context is the *metaprogramming context*. As the name suggests it gives the programmer access to the underbelly of March's implementation. With the metaprogramming context in use programs can be written to do all sorts of brazen and wonderful things, from dynamically redefining words on the fly to changing the very procedure by which March interprets code. It's all there.

The metaprogramming context is some pretty low-level stuff, but the lowest context of them all, is *assembler context*, this context allows a programmer to work with the system just above the bare metal, talking the computer in its native tongue. The assembler context is more or less architecture dependent, and is heavily dependent on the host language in which March is implemented.

Using a context is just a matter of pushing it on the context stack via the `use` word. Contexts are scoped so if we use it in a function definition it will only be available for that function (unless we use the metaprogramming context to help us do otherwise, of course!)

    ; Calculate the area of a circle given
    ; the radius.
 
    (num  circle-area) (num) :
        use math
        2 ^ pi * 2 *

In the example we added `use math` to our word definition so that `pi` would be available to us.

The `use` word is pretty neat in that it uses itself to add a *context use* context to the context stack. This use context includes a word for all defined contexts. In our case one of those is `math`. When `math` is called the use context is popped off the stack and the math context is pushed on to the stack. The use context also has a special word called `|*|` (TODO: stargate?) This word is a catch all for all other words. In effect, the use context blocks any other context from being used and routes any words that it doesn't have definitions for to this method. In this case, the use context would produce an error stating that there is no known context by such-and-such a name.
