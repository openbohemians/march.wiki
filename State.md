Thus far, you may have noticed, There has been no means for shared state. March is a *functional language*. Yet state is unavoidable. It is a fact of the real world.

The problem with state is two-fold.

First, as a programmer it can be difficult to reason about "side-effects" that arise from mutatable state.

The second is due to conflicts that can arise from parallel processes mutating shared state.

In the first case, let us consider a simple example using relatively obvious pseudocode.

    f(x) is x <- 1
    g(x) is f(x) 
            print(x)
    g(5)

What will be printed? For the typical programming language the answer is `5`. In fact, that will seem so obvious to a seasoned programmer, it might be hard for them to imagine the answer could be `1`. It simply depends on the argument passing and variable assignment rules of the language. Numbers are (almost) always *passed-by-value*, which means they are *immutable* and cannot be changed. But in the same language it would not be surprising to see something like,

    f(x) is x << "1"
    g(x) is f(x) 
            print(x)
    g("5")

And fully expect the printout to be "51". Because, strings are *passed-by-reference*.

Notice what has happened in `g(x)`. We cannot depend on `x` being `"5"` for the whole of the definition. In order to keep that `"5"` after the call to `f(x)` we would have to copy it. And of course we would also need to know what `f(x)` does in order to know we need to copy it.

    f(x) is x << "1"
    g(x) is y <- x
            f(x) 
            print(y " became " x)
    g("5")

...

Functional programming fixes this problem by making everything immutable and depending solely on return values.

    f(x) is x << "1"
    g(x) is y <- f(x) 
            print(x " became " y)
    g("5")

Much better. But what may seem a simple fix, has very large consequences -- good for reasoning about our code, but not so good for performance. 

There's actually nothing inherintly wrong with mutability. In our example, if we do not need the original `x`, then it makes no difference.


In the second case, the problem is easy to envision. Imagine a group of accounts all looking at the same set of figures and each working on their own calculations based on those figures. If *all* the accountants are merly *reading* the figures, then there is no real issue. They can all merrily calculate away. But, if there is even one accountant involved who's job is to update those figures, then serious issues can arise. When that accountant grabs a pencil, erases an old figure and writes in a new one, all the other accoumtants have to decide how that change effects their calculations and what to do about it.

The simpilist option is to use the new figure for future calculations, but leave any calculations already completed using the old figure as is -- this may seem an a poor choice, but there are cases where it may not be significant. The next simpilist option is to ignore the new figure and just continue on using the old figure. But if niether of these options are sufficient they can choose to back up to their first use of the altered figure and rerun their calculations. Of course, they could instead just throw up their hands, give their colleague some colorful words and quit. Lastly, a particularly smart and perhaps lazy accountant could get wise, make sure their is only *one* pencil to go around and not do a lick of work until he held it firmly in his hand.

All five of these options are viable and analogous to possible programming solutions.

...

The problem of reasoning ... is a more insidious issue.

...

    : stage
      x real
      y real 
      state ;

...

Given the state such that stage-y is not between 0 and 100, throw an error.

     :: +stage
     : stage-y
       stage.y ;

In this way the state object, stage, is passed *implicitly* to the stage-y word.

    : inc-y
      stage.y 1 + ;
    ;

