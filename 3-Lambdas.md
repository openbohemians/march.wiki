# 3 Lambas

## Lambdas 

Lambda are anonymous functions -- words definitions without a name.

    ( 1 + )

## Mathematical Lambdas

It can be inconvenient to perform complex mathematical calculations on the stack. Primarily this is due to the (re)use of numerous variables and (sub)results. Consider the following.

    == ~ 2 * + < - > ~ /

Is it at all obvious what this does? Unless you are a Stack Fu master, this is about as (to quote...) "clear as mud". 

    2x+y/x-y

For this reason March provides *mathematical lambdas*. 

    \ x y -> 2 x + y / x - y .

