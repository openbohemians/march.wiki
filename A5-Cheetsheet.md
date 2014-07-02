## Core Types

| Full Name                | Abbreviations  | Concrete |
|--------------------------|----------------|----------|
| number.integral          | int  Z         |    X     |
| number.integral.positive | int+ Z+        |          |
| number.integral.negative | int- Z-        |          |
| number.rational          | quo  Q         |    X     |
| number.rational.positive | quo+ Q+        |          |
| number.rational.negative | quo- Q-        |          |
| number.float             | F              |          |
| number.float.positive    | F+             |          |
| number.float.negative    | F-             |          |
| number.complex           | C              |          |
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
