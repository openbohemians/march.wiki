```
:- [ int nat ] ?
  dup 3 mod ~ 5 mod or 
  [ + ] [ drop ] ifte ;
```

```
:- [ nat ] ? ;
: mo3 3 mod 0? ;
: mo5 5 mod 0? ;

:- [ int mo3 ] ? ;
: euler1 + ;

:- [ int mo5 ] ? ;
: euler1 + ;

:- [ int nat ] ? ;
: euler1 drop ;
```

```

[ Person name ]
  10 + @ ;
  

    [ _ * ]
```