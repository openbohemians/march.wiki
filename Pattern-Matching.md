```
:- [ int nat ] ?
  dup 3 mod ~ 5 mod or
: euler1 
  [ + ] [ drop ] ifte ;
```

```
nat mo3 -> bool : 3 mod 0? ;
nat mo5 -> bool : 5 mod 0? ;

int mo3 euler1 —> int : + .
int mo5 euler1 -> int : + .
int nat euler1 —> nil : drop ;
```

```

[ Persone name ]
  10 + @ ;
  

    [ _ * ]
```