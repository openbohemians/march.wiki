Thus far, you may have noticed, There has been no means for shared state. March is a *functional language*. Yet state is unavoidable. It is a fact of the real world. 

    : stage-x real state ;
    : stage-y real state ;

...

Given the state such that stage-y is not between 0 and 100, throw an error.

    :: stage-y 0 100 btw not ;

     : stage-y
       "stage-y is out of bounds"
       error.bounds raise ;
