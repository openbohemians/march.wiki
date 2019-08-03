Thus far, you may have noticed, There has been no means for shared state. March is a *functional language*. Yet state is unavoidable. It is a fact of the real world. 

The problem with state is two-fold.

The first is conflicts that can arise from parallel processes accessing the same data.

The second is the difficulty of reasoning about state side-effects, as a programmer.

In the first case, the problem is easy to envision. Imagine a group of accounts all looking at the same set of figures and each working on their own calculations based on those figures. If *all* the accountants are merly *reading* the figures, then there is no real issue. They can all merrily calculate away. But, if there is one, or more, accountants involved who's job is to update those figures, then serious issues arise.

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

