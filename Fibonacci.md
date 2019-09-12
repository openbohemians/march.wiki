
    : {z+} = {z} 0 >= .

    :: {z+} fib = {z+} .
    : 0 fib = 0 .
    : 1 fib = 1 .
    : _ fib =
      dup 1 - fib 
          2 - fib + .



    : type:t' size:z+' v' =
        BST
      indexable? if
        Array
        Matrix
      else
        queueble? if
          DblList
        else ( stackable? )
          List

    ( do we coerce or add trait? )
    :: {v} {z+} @ = v z ++ ' .
    : {v} {z+} @ =
      ~ vi' coerce
      ~ @

    :: z+' t' v' = 
      z 0 > {
        v z ##
        v t '
      |
        list' t '
      } .

    : [] = 0 a' v' allot .
