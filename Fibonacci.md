
    : z' z+' =
      0 >= .

    : z+' fib = z+' .

    : 0 fib = 0 .
    : 1 fib = 1 .
    : _ fib =
      dup 1 - fib 
          2 - fib + .




    : type:t' size:z+' v' =
      case (compile time future?)
        List
        DblList
        Array
        Matrix
        BST


    : v' = a' 0 v' .

    : [] = v' .
