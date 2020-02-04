Who, What, When, Why and How.
   

    :: Math

      Z+ = Z 0 >= .

      Z+ fib = Z+ .

      0 fib = 0 .
      1 fib = 1 .
      z fib = 
        z 1 - fib 
        z 2 - fib + .

Order matters here. All definitions of fib utilize the type definition of fib made prior. 

Although

    Z+: Z 0 >= .

    fib: Z+ -> Z+ .

    fib: 0 => 0 .
    fib: 1 => 1 .
    fib: z =>
      z 1 - fib 
      z 2 - fib + .

Or 

    Z+ : Z 0 >= .

    Z+ <= Z+ fib :
      0 fib : 0 .
      1 fib : 1 .
      z fib :
        z 1 - fib 
        z 2 - fib + .
    ;

More Forthy?


    : Z+  Z 0 >= ;

    : fib ( 0 -- 0 )
    : fib ( z -- )
