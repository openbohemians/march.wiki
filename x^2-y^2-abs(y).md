```forth
:: n' <= n' n' x^2+y^2-abs(y) ;

: x^2+y^2-abs(y)
  dup <r <r dup * r> dup * r> abs 
  - + ;
```



```forth
:: n' <= n' n' x^2+y^2-abs(y) ;

: x^2+y^2-abs(y)
  dup , 
  dup * . dup * : abs ,
  + _ - ;
```

However, since `(x + y) - z = x + (y - z)` we can also write,

```forth
: x^2+y^2-abs(y)
  dup , 
  dup * _ dup * _ abs
  - + ;
```

Another approach is to use infix meta-operators, where `|` is *sequential appliction* and `&` is *parallel application*.

```forth
: x^2+y^2-abs(y)
  dup * | dup * & abs
  - + ;
```

This approach presents a problem however. The precedence of `|` and `&` is unclear. In the above we assumed `dup * | ( dup * & abs )`, but it could have been (or what if we wanted it to be) `( dup * | dup * ) & abs`?
In this case the result is the same either way, but will it be so in all cases?

Interestingly, `|` is functionally equivalent to `_` from above, allowing us to combine these two approaches.

```forth
: x^2+y^2-abs(y)
  dup * _ ( dup * ) & abs
  - + ;
```

In this case the extra parenthetical isn't strictly necessary, but it clarifies the intent with `&`.

## Quotations

A more Forth approach using quotations.

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  [ ( dup * ) ( [ ( dup * ) ( abs ) ] ¶ ) ] $
  - + ;
```

This is far too "parenthetical". But we can be simplified with a bit of syntax sugar.

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  [ dup * , [ dup * , abs ] ¶ ] $
  - + ;
```

This is much better.

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  $: dup * , ¶: dup * , abs ;¶ ;$
  - + ;
```

```forth
:: num <= num num x^2+y^2-abs(y) ;
: x^2+y^2-abs(y)
  $ dup * , ¶ dup * , abs . .
  - + ;
```

# Local Variables

```forth
:: n' <= x n' y n'
: x^2+y^2-abs(y)
  x x * y y * + y abs - ;
```


So which of these to support?
