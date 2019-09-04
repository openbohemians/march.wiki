

    : z' fib = z' 
      z 0 gte?

    : 0 fib = 0 .
    : 1 fib = 1 .

    : z' z+'
      dup z' -< , 
          z 0 >= .

    : z+' fib =
      dup 1 - fib 
          2 - fib + .
