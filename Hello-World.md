The simpilist...

```forth
"Hello, World!" print
```

But let’s make it a little more interesting and allow us to greet anyone.

```forth
:: Hello

Name =< Text .

+IO <= String
: hello
  greeting write ;

Text <= Name
: greeting
  "Hello, %s." format ;

+IO
: hello-world
  "World" hello ;
```

Alternatively we could use `Name` as a named parameter.

```
:: Hello

Name =< Text .

hello
  greeting print

greeting
  Name “Hello, %s.” format

“Tom” :Name hello .
```
  
