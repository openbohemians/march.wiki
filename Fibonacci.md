
    : Z+` = Z` 0 >= .

    :: Z+` fib = Z+` .
    : 0 fib = 0 .
    : 1 fib = 1 .
    : _ fib =
      dup 1 - fib 
          2 - fib + .
