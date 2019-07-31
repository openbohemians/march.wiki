```forth
:: HelloWorld

: hello-world
  "Hello World!" stdout.puts ;

: name'string hello
  name' hello-message CLI.println ;

: 'string <- name'string hello-message
  "Hello, " name' "." + + ;
```