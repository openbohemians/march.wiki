```
package Sorting api;

fn Partition[T:! Comparable & Movable](s: Slice(T))
     -> i64 {
  var i: i64 = -1;

  for (e: T in s) {
    if (e <= s.Last()) {
      ++i;
      Swap(&s[i], &e);
    }
  }
  return i;
}

fn QuickSort[T:! Comparable & Movable](s: Slice(T)) {
  if (s.Size() <= 1) {
    return;
  }
  let p: i64 = Partition(s);
  QuickSort(s[:p - 1]);
  QuickSort(s[p + 1:]);
}
```

```


@ sortee slice movable comparable ;

: swap ( slice i j )
  pair 2dup get reverse
  value->set ;

: swap ( slice i j )
  slice i get
  slice j get
  slice i set
  slice j set ;

: swaps ( slice )
  0  -- accumulator
  slice with-index (
    slice last .: { drop 1 + } 
  ) map ;
  
: partition ( slice )
  dup dup index ~ swaps swap ;


? subtype Movable €
? subtype Comparable €
? s
: Quicksortable ;

? size 1 .::
: quicksort ; — no-op

? Quicksortable
: quicksort
  = partition split both quicksort ;

