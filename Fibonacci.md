Who, What, When, Why and How.
   

    :: Math

    N fib = N .

    0 = 0 fib .
    1 = 1 fib .
    N = N fib :
      (c) 1 - fib 
      (s) 2 - fib + .

Order matters here. All definitions of fib utilize the type definition of fib made prior. 

Although

    Z+: Z 0 >= .

    fib: Z+ -> Z+ .

    fib: 0 } 0 .
    fib: 1 } 1 .
    fib: z }
      z 1 - fib 
      z 2 - fib + .

More Forthy?

    : 0 fib ; ( no-op )
    : 1 fib ; ( no-op )
    : N fib --
      (c) 1 - fib
      (s) 2 - fib + ;

Well...

    : fib ( N -- N )
      (c) 
      0 = ( 0 ) (
      1 = ( 1 ) (
        (c) 1 - fib
        (s) 2 - fib +
      ) ? ) ? ;


Case...

    : fib
      ( ( 0 = ) ( 0 )
        ( 1 = ) ( 1 )
        ( N = ) ( 
          (c) 1 - fib
          (s) 2 - fib + )
      ) case ;

Or...

    : fib ( N -- N )
      ( 
        0 = ( 0 )> ) ?
        1 = ( 1 )> ) ?
        N = ( 
          (c) 1 - fib
          (s) 2 - fib + ) ?
      )
    ;


Quotations, use them!
 
    ( N ) ( 01∆ ) .

    ( N fib ) ( N ) !
    ( 0 fib ) ( 0 ) .
    ( 1 fib ) ( 1 ) .
    ( z fib ) (
      z 1 - fib
      z 2 - fib +
    ) .
  
Map reduce...

    : fib
      [ 1 2 ] -
      ( fib ) ×
      ( + ) + .
