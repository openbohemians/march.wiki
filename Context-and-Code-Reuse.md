# Context and Code Reuse

March handles modularization via dictionaries. Dictionary are named sets of word definitions. At any given point in a program more than one dictionary can be in use at a time. Dictionaries are put into use by adding them to a special stack. This is called the *context stack* because the state of context stack at any given point in a program defines the *context* in which words are interpreted. Sometimes dictionaries may have the same words defined. Because they are on a stack, dictionaries on the top of the stack take precedence over dictionaries at the bottom of the stack.

Adding a dictionary to the current context is done via the `use` word.

    math: use

Sometimes only a single word from another context is needed, without all the other words being dragged into the current context. Words can be called in this "one-off" fashion by prefixing the word with the name of the dictionary and a period.

    math.pi  -> 3.14159...

Dictionaries can be defined and stored in separate files. When the `use` word or prefix notation is utilized, if a dictionary by the name given is not already compiled into the program, March will go to disk to find it. A very simple conventions-based dictionary management system is used to locate dictionaries.

TODO: Flesh out the dictionary management system.

