Thus far, you may have noticed, There has been no means for shared state. March is a *functional language*. Yet state is unavoidable. It is a fact of the real world. 

    state 
      : stage-x real
      : stage-y real

...

Given the state such that stage-y is greater than 100, throw an error.

    :: stage-y 100 :.

      : stage-y show
        "stage-y is out of bounds"
        error.bounds raise ;
