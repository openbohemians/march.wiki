```forth
::: HelloWorld

:: Console hello-world
: hello-world
  "Hello World!" write ;

:: Console String hello
: name hello =
  name hello-message write ;

:: String = String hello-message
: name hello-message
  "Hello, " name "." + + ;
```