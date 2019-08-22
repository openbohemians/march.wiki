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
