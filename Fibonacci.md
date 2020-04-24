Who, What, When, Why and How.
   
For comparison a traditional Forth implementation might be written as follows.

    : fib ( n -- n' )
      case
        0 of 0 endof
        1 of 1 endof
        dup  1 - fib
        swap 2 - fib +
      endcase ;

There is no type checking...

    nat = num 0..00 ? .

    nat <= nat .

    0 fib = 0 .
    1 fib = 1 .
    z fib = z 1 - fib 
            z 2 - fib + .

Order matters here. All definitions of fib utilize the type definition of fib made prior. 

    z = nat .
    nat = z fib' .

    0 fib = 0 .
    1 fib = 1 .
    z fib = z 1 - fib 
            z 2 - fib + .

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

Case...

    : fib
      ( 0 = ( 0 )
        1 = ( 1 )
        N = ( 
          (c) 1 - fib
          (s) 2 - fib + )
      ) case ;

Or...

    : fib ( N -- N )
      ( 
        0 = ( ✓ ) ?
        1 = ( ✓ ) ?
        _ = (
          (c) 1 - fib
          (s) 2 - fib + ) ?
      )
    ;


Quotations, use them!
 
    ( N ) ( 0∆1 ) .

    ( N fib ) ( N ) !
    ( 0 fib ) ( 0 ) .
    ( 1 fib ) ( 1 ) .
    ( z fib ) (
      z 1 - fib
      z 2 - fib +
    ) .
  
Map reduce...

    : _ fib
      [ 1 2 ] -
      ( fib ) ×
      ( + ) + .
