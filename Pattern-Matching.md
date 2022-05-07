# Type Matching

Type pattern matching checks the top of the stack to ensure values match a type pattern.

```
-1 2 ( int nat ) ?
> true
```

Type matching is generally used to define the *context* of a word definition and thus is rarely used in a word's body of code.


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

# Structural Patterns

Structural patterns match in the *form* of data on the stack. 

For instance we might want to match a *map* that contains a `name` key.

```
{ name: 'Tom' }
{ name } ?
> true
```

Structural matching is very flexible…

```
{ name: 'Tom' }
{ name: _ } ?
> 'Tom'
```

=> struct .
:: Person
new : {
  name: 40 String,
  dob: 2022-10-12
} struct

{ dob } => int .
age == dob year today year - .

```

Array patterns 

```
    [ _ * ]
```

Q: Do we really need pattern matching (as such)? Is it not enough to use normal words to do the same things? For instance

    { name: Tom }
    { name } keys?
    > true


