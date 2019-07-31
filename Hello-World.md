```forth
::: HelloWorld ;

: hello-world
  "Hello World!" Stdout.puts ;

:: String ;
: name' hello
  name' hello-message CLI.println ;

:: String <= String ;
: name' hello-message
  "Hello, " name' "." + + ;
```