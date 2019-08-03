Thus far, you may have noticed, There has been no means for shared state. March is a *functional language*. Yet state is unavoidable. It is a fact of the real world. 

    state stage
    : x real ;
    : y real ;

...

Given the state such that stage-y is not between 0 and 100, throw an error.

     :: +stage

     : stage-y
       stage.y ;

The problem with state is two-fold.

1. Parallel processes 
2. Side-effects 

    : inc
      stage.y' 1 + => stage.y
      stage commit ;
