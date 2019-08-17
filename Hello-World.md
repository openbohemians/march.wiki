```forth
::: HelloWorld

:: Console
: hello-world
  "Hello World!" write ;

:: Console 
   name String ( a person's name )
: hello
  name hello-message write ;

:: String =
   name String ( a person's name )
: hello-message
  "Hello, " name "." + + ;
```