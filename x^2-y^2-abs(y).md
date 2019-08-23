```forth
: x^2+y^2-abs(y)
  dup , 
  dup * _ dup * _ abs ,
  + _ - ;
```

However...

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

Interestingly, `|` is equivalent to `_` from above.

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
