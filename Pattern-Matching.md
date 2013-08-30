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

