The simpilist...

```forth
"Hello, World!" Stdout.write
```

But...

```forth
::: HelloWorld

: hello-world
  "World" hello ;

:: -Console String hello ;
: hello
  hello-message write ;

:: String <= String hello-message ;
: hello-message
  "Hello, %s." format ;
```

```
:: Hello

Name =< Text .

hello =
  greeting print .

greeting =
  Name “Hello, %s” format .

“Tom” :Name hello .
```
  
