The simpilist...

```forth
"Hello, World!" Stdout.write
```

But...

```forth
:: Hello

: hello-world
  "World" hello ;

:: -Console String hello ;
: hello
  greeting write ;

:: String <= String greeting ;
: greeting
  "Hello, %s." format ;
```

```
:: Hello

Name =< Text .

hello =
  greeting print .

greeting =
  Name “Hello, %s.” format .

“Tom” :Name hello .
```
  
