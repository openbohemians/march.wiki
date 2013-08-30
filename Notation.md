Just like Forth our new derivative uses [Reverse Polish Notation](), also known as Postfix Notation. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical notation:

    3 * 2 + 5    -> 11

But what if we really want to add `2` and `5` first and get `21`? In that case we have to add parenthesis to indicate precedence because by default the `*` operator always take precedence over `+`. Even if you swapped the positions of the two operations it would not matter.

    2 + 5 * 3    -> 30

So we have to add the parenthesis:

    3 * (2 + 5)  -> 21
    (2 + 5) * 3  -> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    -> 21

This is not to say there are no downsides to postfix notation. Let's be honest here. In most languages `2 + 3` can be stripped of spaces to just `2+3`, that's nice, but not so beneficial to outweigh the benefits of postfix notation. No, the worse downside is simply that our mathematical education has shown us infix notation day after day after day. We simply aren't used to it, and it does take a while to "acclimate* to, to be sure.

While our language is like Forth in the use of postfix notation, it differs from Forth on a few significant accounts.

### Indention

The most significant difference is that it is indention sensitive. Some words can take a trailing function block argument, this argument can be satisfied with indented code. For example:

    [ 1 2 3 ] map
        2 +

Is the same as writing:

    [ 1 2 3 ] ( 2 + ) map

Conceptually think of the code running downward adjunct to `map` rather then thinking the indented code comes after `map`.

### Spacing and Punctuation Words

Another difference is that spacing rules are relaxed for certain constructs. For example, the above can also be written:

    [1 2 3](2 +) map

The spaces before and after brackets are not necessary. We do this because we never want there to be a `((` word in contrast to a `(` word. Code simply becomes too hard to read if such patterns became common place.

Another notation you will see much less of is mixed alphanumeric-with-punctuation words. Words like `0=` would instead have a more readable form such as `zero?`. As of yet there are no hard rules about this, and it may just remain a matter convention only. In time we may make some more stringent rules. At the very least trailing punctuation of `?` and `!` will always be allowed.


