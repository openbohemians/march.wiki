# Super Powers

## Superposition

### All About Mappable

In many programming languages, *map* is the name of a higher-order function that applies a given function to each element of a list, returning a list of results. It is often called *apply-to-all* when considered in functional form. In Haskell, the concept is further generalized for any object kind *Functor*, not just lists, and the corresponding method is called *fmap*.

We could define a `map` function in March as well, something like:

```  
map (list block -> list) :
  skip behead   -> [t] h b
  tuck          -> [t] b h b
  yield         -> [t] b v
  skip map      -> ([t] b map) v
  cons          -> [... v]
```

More concisely,

```  
map (list block -> list) :
  behead 2. tuck. yield. map 2. cons.
```

Then we can write:

    [1 2 3] (1 +) map.  -> [ 2 3 4 ]

March can also use pattern matching. For example, we could use a pattern to set local variables and use the variables to more clearly define the map word.

```  
map (list block -> list) :
  ([h|t] b) !
  t b map h cons
```

But we can also use comprehensions and build the map directly.

```
[1 2 3] (1 + | @) compose  -> [2 3 4]
```

Which essentially says to apply `1 +` to the head of the list and recursively apply the same comprehension to the tail of the list. We could use this to write a much nicer version of the `map` word, e.g.

    map (list block -> list) :
      (yield | map) compose

(TODO: Should head and tail be reversed for March since the stack is appended to the left?)

## March's Mappable Super Power

But March has something even nicer called the *superposition* operator. It is written as a diamond `<>` (better idea?) and operates on a list, or any mappable type, putting on the stack an entity that is conceptually all the elements of a list at once. When used as an argument to a word, every element becomes the argument to that word and the result is a new list.

    [1 2 3] <> 1 +  -> [2 3 4]

## Superdistribution

### All About Folding

In functional programming, fold – also known variously as *reduce*, *accumulate*, *aggregate*, *compress*, or *inject* – refers to a family of higher-order functions that analyze a recursive data structure and recombine through use of a given combining operation the results of recursively processing its constituent parts, building up a return value.

### March's Folding Super Power

March has another similar operator, `<}`. It does much the same thing as the superposition operator, but instead of applying a word or block to each element independently, it applies them in succession.

    [1 2 3] <} ^  -> 9 ((3^2)^1)

    [1 2 3] {> ^  -> 1 ((1^2)^3)

This is equivalent to `3 + 2 + 1 +` and `1 + 2 + 3 +` respectively.


