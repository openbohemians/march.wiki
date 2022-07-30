Who, What, When, Why and How.

# Traditional Forth

For comparison a traditional Forth implementation might be written as follows.

    : fib ( n -- n' )
      dup 0 < if
        error
      else
        case
          0 of 0 endof
          1 of 1 endof
          dup  1 - fib
          swap 2 - fib +
        endcase 
      endif


Note that many Forth implementations of `endcase` consume the TOS (top of stack), in which case the above example would require a "throw-away" value to be placed just before the `endcase` invocation.

There is no type checking...

# Adding Types

    : n as u0 ;

    : fib ( 0 -- 0 ) ;
    : fib ( 1 -- 1 ) ;
    : fib ( n -- n' )
      = 1 - fib
      ~ 2 - fib + ;

# Sigh

    "-n" : 0 n - .

    n0 d0 / n1 d1 / * :
      n0 n1 * d0 d1 * / .
    

    0  = 0 fib ;
    1  = 1 fib ;
    n' <- n fib :
       : 1 - fib
       ~ 2 - fib + ;

# More Thoughts

    :: n {: u* ;

    :- 0 .
    : fib ;

    :- 1 .
    : fib ;

    :- n .
    : fib
      = 1 - fib
      ~ 2 - fib + ;

# 

    ? laser on? 
    ? .: 
    : foo ( a b )
    ? ::
    : foo “equal” 
    

    context laser-on-get
      .: laser-on and ;

    laser-on-gt foo
      … ;

    
# Case like?

    : fib
      0 -> 0 ;
      1 -> 1 ;
      n => n 1 - fib
           n 2 - fib + .

# Another Idea

    u* fib -> u* .

    _ fib :
      = 1 - fib
      ~ 2 - fib + .

    1 <- 1 fib .

    0

# Concurrently

    Natural <- Natural ::

    : fib 0 ;; no-op
    : fib 1 ;; no-op
    : fib n ->
      + <> ( fib - 1 , fib - 2 ) ;



    N <- N fib 
      _ 1 - fib ‗ 2 - fib + .



    r <- ( r r r ) f :
      _ ( = × ) ( ( = × ) ( abs ) © ) ® + - .

    r <- x/r y/r z/r : f
      x x * y y * + y abs - .

      _ = _ = = .
      _ _ × _ _ × _ abs .
      _ _ + _ - .
      

# Shared Type Signature

    z fib = 
      z 1 - fib 
      z 2 - fib + .
    0 fib = 0 .
    1 fib = 1 .

# Localizing Types

    z ∈ Nat .
    z fib ∈ Nat .
    z fib = 
      z 1 - fib 
      z 2 - fib + .
    0 ∈ Nat .
    0 fib = 0 .
    1 ∈ Nat .
    1 fib = 1 .

Order matters...
    fib 0 : 0 .
    fib 1 : 1 .
    fib z : 
      + fib - 2 z
        fib - 1 z .

Although

    Z+: Z 0 >= .

    fib: int -> int .

    fib: 
      0 { 0 ,
      1 { 1 ,
      z {
        z 1 - fib 
        z 2 - fib + .

More Forthy?

    | 0 | fib ; ( no-op )
    | 1 | fib ; ( no-op )
    | N | fib --
      (c) 1 - fib
      (s) 2 - fib + ;

Sub-definitions

    : fib
      : 0` ;
      : 1` ;
      : N`
        (c) 1 - fib
        (s) 2 - fib + ; ;

Or...

    : fib ( N -- N )
      ( 
        0 = ( ✓ ) ?
        1 = ( ✓ ) ?
        (c) 1 - fib
        (s) 2 - fib +
      )
    ;

Blah...

    : fib -> z
      z 1 - fib
      z 2 - fib + ;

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


More shit...

    <- Natural .
    -> Natural .
    : fib 
      1 - fib
      2 - fib + .

