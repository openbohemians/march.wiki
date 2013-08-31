Just like Forth our new derivative uses [postfix notation](), also known as *reverse polish notation*. Postfix notation is very convenient because it simplifies the rules of precedence. Consider the typical mathematical [infix]() notation:

    2 + 5 * 3    -> 30

Notice the multiplication occurred first. This is because, by default, the `*` operator always take precedence over `+`. If we really wanted to add `2` and `5` first and get `21`, we'd have to add parenthesis to indicate this desired precedence.

    (2 + 5) * 3  -> 21

With postfix notation this is not necessary. There is one logical way to do it, and only one, and no ancillary punctuation is required.

    2 3 + 5 *    -> 21

Of course, there is one unfortunate downsides to postfix notation. Let's be honest here. Our mathematical educations have exposed us to infix notation day in and day out. We simply aren't used to it. It does take some time to acclimate to it. But if you do so, it will pay for itself many fold.

While our language is like Forth in the use of postfix notation, it differs from Forth's notation on a few significant accounts.

### Indention

Our language is indention sensitive. Some words take a trailing lambda argument, this argument can be satisfied with indented code. This is sometimes called a *block* function. For example:

    [ 1 2 3 ] map
        2 +

Is the same as writing:

    [ 1 2 3 ] \( 2 + ) map

Conceptually think of the code running downward adjunct to `map` rather then thinking of it as indented code coming after `map`.

### Spacing

Another difference is that spacing rules are relaxed for certain constructs. For example, the above can also be written:

    [1 2 3] \(2 +) map

The spaces before and after bracket characters, such as `{ }`, `[ ]` and `( )`, are not necessary. We do this because we never want there to be a `((` word in contrast to a `(` word. Code simply becomes too hard to read if such patterns became common place.

### Punctuation Words

Another notation that occurs much less is mixed alphanumeric-punctuation words. Words like `0=` are replaced with more readable word like `zero?`. As of yet there are few hard rules about this, and it may just remain a matter convention. In time we will nail down these restrictions. At the very least trailing punctuation of `?` and `!` will always be allowed.
