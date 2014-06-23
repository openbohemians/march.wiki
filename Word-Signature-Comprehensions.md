
    {int? int? avg -> int} : 
       + 2 /

    {(int ?, 2 gt?) int? avg} : 
       + 2 /

    {(dup int ? swap gt? > and) int? avg} : 

    int>2 type-def :
      dup int ? ,
      2 gt?
      and

    {int>2? int? avg} : 

    {(int ? , 2 gt? and) int? avg} : 

Stack image comprehensions differ from other comprehensions in that the swap operator `,` is given a variant definition within their context. If `false` occurs before the swap operator than the comprehension is short-circuited and whole is taken to evaluate to `false`.

      (int int2 -> type) :
         2 >

    ( int2 int foo -> int +io )
    