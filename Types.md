Due to the philosophy of letting the computer do the heavy lifting, the March type system is relatively simple.

    TYPE.
      SCORE
        INTEGER subset
        0 min
        0xFFFFFFFF max
        rotate overflow

    SCORE.
      SCORE double-bonus
          2 *


## Numbers

    1.200  ;; literal decimal precise to 1 in 1,000

    1200e-3

    1.2p-3

Numbers may also be limited in range.

    5@[1,100]



Patterns

    NNN-AAA-XXXX
