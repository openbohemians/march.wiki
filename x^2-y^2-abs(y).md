```forth
: x^2+y^2-abs(y)
  dup , 
  dup * _ dup * _ abs ,
  + _ - ;
```

However, since `(x + y) - z = x + (y - z)` we can also write,

```forth
: x^2+y^2-abs(y)
  dup , 
  dup * _ dup * _ abs
  - + ;
```

Or is this better?

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  dup * | dup * & abs
  - + ;
```

This approach presents a problem however. The precedence of `|` and `&` is unclear. In the above we assumed `dup * | ( dup * & abs )`, but it could have been (or what if we wanted it to be) `( dup * | dup * ) & abs`?

Interestingly, `|` is functionally equivalent to `_` from above, allowing us to combine these two approaches and in doing so, resolve the precedence issue in an elegant way.

A more Forth approach using quotations.

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  [ ( dup * ) ( [ ( dup * ) ( abs ) ] ¶ ) ] $
  - + ;
```

This is far to "parenthetical". But we could use some syntax sugar.

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  [ dup * , [ dup * , abs ] ¶ ] $
  - + ;
```

This is much better.

So which of these to support?
