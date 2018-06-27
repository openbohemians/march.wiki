## Stack Gymnastics

<i><b>I always wanted to be a gymnast. I thought there could nothing more freeing and exhilarating than flying through the air doing a twisting triple somersault. Unfortunately such endeavors take a great deal of perseverance, especially from one's parents. As good a provider as my father was, he was always working. And as loving as my mother was, she simply did not have that *driving* personality --the one that drives there kids all over hell and back.</b></i>

Probably the most notorious obstacle to the readability of Forth programs is the extensive use of stack  manipulation words. The intent of definition can quickly get lost a plague of `swap`, `drop` and `roll`. As March is a stack-based language like Forth, working with the stack is of course necessary, but for all the benefits we gain from stack-oriented programming, we should make efforts to mitigate it's short-comings too.  March does this a number of ways.

### Stack Manipulation

The first approach is simply a matter of convention. When performing a swap or a rotation or what have you, do not think of it as an operation in itself, but rather think of it as an adjustment to the next non-manipulation word. In other words, think of it as as **adjective**. So a *swap* followed by *foo* is not just a *swap* and a *foo* but a ***swap-foo*** --a variant of *foo* with its arguments reversed. Now we can talk about things like *swap-duplicate-addition* for `swap dup +` and *over-division* for `over /`. Man, now we sound smart! Granted the naming scheme given to us by Forth does not lend itself all that well to this way of thinking. March attempts to offer some improvements in that regard, but otherwise it has all the typical Forth words.

| Word    | Image                              |
|---------|------------------------------------|
| `drop`  | `(a --)`                           |
| `nip`   | `(a b -- b)`                       |
| `dup`   | `(a -- a a)`                       |
| `rot`   | `(a b c -- b c a)`                 |
| `rot-`  | `(a b c -- c b a)`                 |
| `swap`  | `(a b -- b a)`                     |
| `over`  | `(a b -- a b a)`                   |
| `tuck`  | `(a b -- b a b)`                   |
| `dup?`  | `(a -- a) or (a --)`               |
| `pick`  | `(xn .. x1 x0 n -- xn .. x1 xn)`   |
| `roll`  | `(xn .. x1 x0 n -- xn-1 .. x1 xi)` |

If you are familiar with Forth you will notice we moved the `-` on `rot` and `?` on `dup` to the back instead of the front.

**TODO: HOW CAN WE IMPROVE?**

| Word    | Alias          |
|---------|----------------|
| `cross` | `swap`         |
| `shift` | `rot-`         |
| `under` | `tuck`         |


### Function Concatenation

March, like Forth, is inherently function composition.

We introduce *function concatenation*

    ] 2 3 4 5 * * +
    2 3 20 * +
    2 60 +
    62

    ] 2 3 4 5 *|* +
    6 20 +
    26


### Under Adverb

March simplifies more complex stack manipulations with the *under adverb*. Adverbs are explained in .... For now ...

    1 2 3 _ +     -->  3 3
    1 2 3 _ swap  -->  2 1 3

Where `_` places ..., we can go further down the stock by simply adding additional *under* adverbs.

    1 2 3 4 _ _ swap  -->  2 1 3 4

The underscores can be combined to save some white space.

    1 2 3 4 __ swap  -->  2 1 3 4

**TODO: Use `.` instead of `_`?**

Two special operators provided by March come in very handy here. `>|` moves to the top, and `|<` moves from the top.

    1 2 3 4 _ _ >|  -->  1 3 4 2
    1 2 3 4 _ _ |<  -->  1 4 2 3

### Local Variables

**Haven't decided if you will support local variables yet.**

Now let's really get serious about "pronouns". The idea is actually quite similar to stack transforms, but instead of arranging the local stack, we are binding it to variable names. We do this with the `<=` operator.

    : avg (int int -- int)
      (x y) <=
      x y + 2.0 / ;

Local variables are great for handling complex cases, but that add a lot of unnecessary weight to simple definitions, and as Chuck Moore would argue, if you are using them it's because your word definition needs to re-factored. But ultimately its best to do whatever works for you.

### Infix Notation

    : avg (int int -- int)
      ( x y | x + y / 2.0 ) ;

### Processing multiple points on the stack,

    : between-zero-and-one? (Z -- B)
      1 lt? $ 0 gt? and ;

    : between-zero-and-one? (Z -- B)
      &( 1 lt? | 0 gt? )& ;

The `$` represents the stack as it stand upon entry of the the method. It is *as if* the the whole local stack is copied there. These behave as separate threads of execution (light-weight threads) and run concurrently. When complete the results are joined into a single stack.

    : between-zero-and-one? (int)
      | do 
          1 lt?
        done 
      | 0 gt?
      and? ;

# Pattern Matching

List-oriented languages, such as Lisp, Erlang and Haskell, have a very handy feature called *pattern matching*. In it basic form pattern matching allows the programmer to access a link list in a very concise fashion. For example in Haskell we can define the `head` and `tail` functions using pattern matching like so:

    head (a:_) = a
    tail (_:b) = b

To clarify, the head of a list is it's first item and the tail of a list is the list of everything else. So for instance:

    head [1 2 3]  => 1
    tail [1 2 3]  => [2 3]

Because of the nature of linked lists being nodes pointing in one direction to other nodes, list-oriented languages only ever offer the ability match the head and tail of a list. You won't see, for example, any foot matching, so to speak. This is an unfortunate limitation. And although it can often be worked around, e.g. reversing a list, it nonetheless means more cognitive worry of the programmer.

Thankfully, by using trees in place of lined lists, we do not have such constraint. We can match the foot just as easily as the head. In fact we can match both at the same time.

    head (a *) = a
    tail (_ *b) = b
    head_and_foot (a * b) = [a b]

Using an `*` notation we can pattern match along a wide variety of criteria. And this is just pure pseudo-code at this point, there may capable notations as well.

Now that's all fantastic for lists, but you and I know that under the hood there is a tree. Would it not be possible to deal with a tree in much the same fashion. After all, if pattern matching is so useful for a list why not also a tree. Lets try it.

    root (c < _ _) = c
    left (_ < l _) = l
    rght (_ < _ r) = r

We use essentially the same pattern as we use for lists except we add `<` and `>` to point to the root node. Since these "branch symbols" give us enough information we can leave out any part we don't need and we can even flip the root to the right side of the expression.

    root (c <) = c
    root (> c) = c
    left (< l) = l
    rght (r >) = r

So how might we match the leafs of the left and right branches? The obvious approach is to add sub-patterns.

    left_root (_ < (_ < l2 _)) = l2
    rght_root (_ < (_ < _ r2)) = r2

However we don't actually need to do this. We can just add a `<` or `>` for each additional level.

    left_root (< < l2) = l2
    rght_root (r2 > >) = r2

To get a whole subtree, rather than just the node, we can again introduce the `*` notation.

    left_tree (*lt >) = lt

So what can we do with out tree matching. Well, for starter how about a simple traversal.

    traverse <> = nothing
    traverse (c < *l *r) =
      traverse l
      visit c
      traverse r

### Stack Transforms

Stack transforms are another way to handle stack manipulation, using the same `$'` operator. But instead of a number we give it a symbol table.

    (a b c -- c b a) $'

With a stack permutations and transforms, the arrangement of stack can be adjusted once to meet the needs of all the following words with few, if any, additional stack manipulations to follow. Indeed it is good indication, if difficult to achieve, a word is likely too long and needs re-factoring. 

Stack transformations can get rather clever, thanks to *pattern matching*. This allows transformations to take  into account lists.

    ([x t*] -- x) $'

Take the head of a list and dispose of it's tail. Or conversely,

    ([x t*] -- t) $'

Though probably the more use:

    ([x t*] -- t x) $'
