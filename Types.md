Due to the philosophy of letting the computer do the heavy lifting, the March type system is relatively simple.


## Numbers

    1.200  ;; literal decimal precise to 1 in 1,000

    1200e-3

    1.2p-3

Numbers may also be limited in range.

    5@[1,100]

# Characters

# Lists

# 

Three varieties, Records, Structures and Hash Maps.

# Trees



# Patterns

    NNN-AAA-XXXX


# Type Sets

    :: TYPE
    : SCORE
        0 0xFFFFFFFF INTEGER ;

    :: SCORE <= ogre-hp ;
    : ogre-hp
      100 ;

    :: SCORE <= SCORE double-bonus ;
    : double-bonus
        2 * ;
