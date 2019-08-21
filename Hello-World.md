```forth
::: HelloWorld

: hello-world
  "World" hello ;

:: -Console 
   oo string :name ( a person's name )
: hello
  name :name hello-message write ;

= String
+ name String ( a person's name )
: hello-message
  "Hello, " name "." + + ;
```