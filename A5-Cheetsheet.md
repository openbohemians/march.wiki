Below is table listing all built-in types. To the left is the full canonical name of the type, followed by the common name and then aliases. The common name is what March typically uses in error messages and the like rather then the full name in order to keep messages concise. Notice also that common mathematical alias are provided, which should give mathematicians something to cheer about.

Note that type names are not case-sensitive. So, for example, `Int` and `int` would mean the same thing.

## Core Types

| Full Name                | Abbreviations  | Concrete |
|--------------------------|----------------|:--------:|
| number.integral          | `int`  `Z`     |    X     |
| number.integral.positive | `int+` `Z+`    |          |
| number.integral.negative | `int-` `Z-`    |          |
| number.rational          | `quo`  `Q`     |    X     |
| number.rational.positive | `quo+` `Q+`    |          |
| number.rational.negative | `quo-` `Q-`    |          |
| number.float             | `F`            |          |
| number.float.positive    | `F+`           |          |
| number.float.negative    | `F-`           |          |
| number.complex           | `C`            |          |
|                          |                |          |


    COMMON NAME    ABBREVIATION  FULL NAME       ABSTRACT CONSTRUCTION

    nil            ~
    null

    true           t             boolean.true
    false          f             boolean.false
    boolean        b             boolean         true | false

    num            n             number
    int            z             number.integer
    quo            q             number.quotient
    float          f             number.float
    complex        c             number.complex

    matrix         x             collection.matrix
    list           l             collection.list

    set            s             collection.set
    keyset         ks            collection.keyset
    map            m             collection.map
    dict           d             collection.dictionary

    tree           tr            graph.tree

    sequence       seq                             
    range          rng                             

    name
    symbol         sym
    text           txt
    blob
    lambda         \
