Due to the philosophy of letting the computer do the heavy lifting, the March type system is relatively simple.

# Cell / Binary

This is the simpilist data type, and it is a concrete type.

# Numbers

    1.200  ;; literal decimal precise to 1 in 1,000

    1200e-3

    1.2p-3

Numbers may also be limited in range.

    5@[1,100]

Concrete subtypes include z8, ...

# Characters

A character (?-gram) is simply a 32-bit cell representing a Unicode codepoint.

A text string is simply a list of characters.

Representing strings as UTF-32 may not be the most efficient, but it is simple.

# Lists

Lists are the abstract data type... an ordered list of datum.

Concrete forms of List are:

* Array
* Matrix (?)
* Linked List
* Double Linked List
* Search Tree (BST)

# Named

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
