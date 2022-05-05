```
nat => bool .
mo3 == 3 mod 0? .
mo5 == 5 mod 0? .
int nat => int .
euler == drop .
int mo3 => int .
euler1 == + .
int mo5 => int .
euler1 == + .
```

```
nat mo3 -> bool : 3 mod 0? ;
nat mo5 -> bool : 5 mod 0? ;

int mo3 euler1 —> int : + .
int mo5 euler1 -> int : + .
int nat euler1 —> int : drop ;
```

```

=> struct .
:: Person
new : {
  name: 40 String,
  dob: 2022-10-12
} struct

{ dob } => int .
age == dob year today year - .


    [ _ * ]
```