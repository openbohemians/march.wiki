# Flow Control

### Conditionals

Zero `0` is false and `1` is true.

    ] 0 <: "true" | "false" :>
    "false"
    ] 1 <: "true" | "false" :>
    "true"



#### 3.2.1 Boolean Conditions

    { true | false }

    { [ 0 = ] this | [ 1 = ] that | [ 2 = ] other }

#### Switch Cases

    ( = ) { [ 0 ] this | [ 1 ] that | [ 2 ] other }


## Loops

March has a single looping construct, that is actually reminiscent of old-school `goto`.

Until

    0 { 4 eq? ⎇  1 + }

First do `1 +` then ... This is loop-until.

    0 { 1 +  4 eq? ⎇ }

A *while-loop* is simply the inverse of an until-loop.

    0 { 4 eq? ~ ♺  1 + }

    0 { 1 +  4 lt? ~ ♺ }

Hmm... we will have to copy the top of the stack to prevent `lt?` from removing the accumulator.


