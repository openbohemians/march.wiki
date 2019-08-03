Thus far, you may have noticed, There has been no means for shared state. March is a *functional language*. Yet state is unavoidable. It is a fact of the real world. 

The problem with state is two-fold.

1. Parallel processes 
2. Side-effects Reasoning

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

