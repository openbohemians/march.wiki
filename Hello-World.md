```forth
:: HelloWorld

: hello-world
  "Hello World!" CLI.println ;

: name`str hello
  name` hello-message CLI.println ;

: `str <- name`str hello-message
  "Hello " name` + ;
```