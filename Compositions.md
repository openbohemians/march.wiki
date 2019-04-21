An oft sited down side of concatinative languages is stack juggling. March largey alleviates this problem via word composition.

## Function Composition

First we should point out that inherent in the nature of concatenative language is function composition -- the application of a functions results by another function. In mathematical terms `g(f(x))` and in March `x f g`. Thus, in March, whitespace is the functional composition operator. 

Concative syntax allows for other forms of composition. In March these other forms are written with a special infix symbol linking the words without whitespace.

## Duplicative Composition 

Duplicative composition is the application of two or more words on the same stack space. It is called duplicative because it generally helps avoid the use of `dup`.

    [ 1 2 3 ] sum/size ÷
    [ 1 2 3 ] sum&size ÷

    [ 1 2 3 ] (sum) (size) bi ÷

    [ 1 2 3 ] (sum size) &. ÷

The result of this example is equivalent to,

    [ 1 2 3 ] dup sum swap size ÷

However there is an important and subtle difference. The compositional form will make use of the same stack data without the creation of a duplicate as long as the data is not mutated. If it is mutated March utilizes a copy-on-write strategy (COW) to prevent race conditions etc.

## Sequential Composition

Another form of composition that is useful in the reducing the use of `swap` and the use of the memo stack is sequential composition.

    2 3 sqr•sqr + 2 √
    2 3 sqr•sqr + sqrt

Equivalent to,

    2 3 sqr swap sqr + 2 √


## Modality?

    ~div

    swap div
