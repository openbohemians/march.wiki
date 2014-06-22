# Super Powers

## Superposition

Functional languages have `map`. In Haskell, any object that supports map is considered a *Functor*.

We could define a `map` function in March as well, something like:

```  
map (list block -> list) :
  behead ..    -> [t] h b
  tuck .       -> [t] b h b
  yield .      -> [t] b v
  map ..       -> ([t] b map) v
  cons .       -> [... v]
```

```  
map (list block -> list) :
  behead .. tuck . yield . map .. cons .
```

Then we can write:

    [1 2 3] ( + 1 ) map .  -> [2 3 4]

March can also use pattern matching and list comprehensions.

    [1 2 3] [ 1 +. | @. ].  -> [ 2 3 4]

Which essentially says to apply `1 +` to the head of the list and recursively apply the same comprehension to the tail of the list. We could use this to write a much nicer version of the `map` word, e.g.

    map (list block -> list) :
      [ . | @ . ] .

(TODO: Should head and tail be reversed for March since the stack is appended to the left?)

But March has something even nicer called the *superposition* operator. It is written as a diamond, `<>` and operates on a list, putting on the stack an entity that is simultaneously all the elements of a list in one. When used as an argument to a word, every element becomes the argument to that word and result is a new list.

    [1 2 3] <> . 1 + .  -> [2 3 4]

## Superdistribution

March has another similar operator, `/\` (it is supposed to be delta symbol). It does much the same thing as the superposition operator, but instead of apply the word to each element independently, it applies it successively building the stack.

    0 [1 2 3] /\ . + .  -> 6

This is equivalent to:

    0 1 + . 2 + . 3 + .

