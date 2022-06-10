Ah, yes… the venerable Hello World example. Of course the simplest solution is the REPL line of code.

```forth
"Hello, World!" print
```

But that’s not very interesting. Let’s go a little further with a module for displaying specialized greetings.

```forth
:: Hello

: Name ( Text —- Text ) ;

Text <= Name
: greeting
  "Hello, %s." format ;

+IO <= Name
: hello
  greeting print ;
```

Usage…

```
  "World" hello ;
```

Alternatively we could use `Name` as a named parameter.

```
:: Hello

Name =< Text .

hello
  greeting print

greeting
  Name @ “Hello, %s.” format
```

Usage…

```
“Tom” Name ! hello .
```
  
