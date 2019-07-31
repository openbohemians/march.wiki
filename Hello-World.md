```forth
::: HelloWorld ;

: hello-world
  "Hello World!" write ;

:: String ;
: name' hello
  name' hello-message write ;

:: String <= String ;
: name' hello-message
  "Hello, " name' "." + + ;
```