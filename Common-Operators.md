# Math Operators

    N N -- N | L N -- L | N L -- L | L L -- L

    +    Add
         Subtract
    -+   Left Subtract
    ×    Multiply
         Divide
    ÷×   Left Divide
         Power
         Log
         Exp

# Stack Operators

    A
    .    Copy (dup)
    !    Drop

    A A
    <>   Swap

    A A A -- A A A
    <<>   Rotate Left. (3)
    <>>   Rotate Right (3)

# Return Stack Operators

    <+>   Push
    <->   Pop 
    <.>   Copy
    <!>   Drop

# List Operators

    [+]  Push to top (cons)
    [-]  Pop from top
    [¢]  Copy from top
    [!]  Drop top
    [|+] Push to bottom
    [|-] Pop from bottom
    [|¢] Copy from bottom
    [|!] Drop bottom ( l' a' [|+] )
    [×]  Merge ( l' 2 × | l' z ×  z' )
    [÷]  Divide
    @    Get
    @=   Put
    @^   Insert
    @!
