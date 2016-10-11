Unlike Forth, March is a *statically typed* language. In short, what this means is that data types and operations that act on them are all predetermined at *compile time*.

...

Let's take an example. 

**PLEASE NOTE: Exact notions are in flux!**

What if we want a word to simply tell us if one number is greater than another. We might write this:

```
  : foo ( int )
    0 gt? then:
      "It is more than zero." stdout print
    else:
      "It is less than zero." stdout print ; ;
```

But notice, this only takes integers. What if we want it to take floating-point numbers too? We could write another method, of course.

```
  : foo ( float )
    0 gt? then:
      "It is more than zero." stdout print
    else:
      "It is less than zero." stdout print ; ;
```

So now the word `foo` takes either an integer or a floating point number. If we try to pass any other type of data it will error.

This violate the DRY principle -- Don't Repeat Yourself.

So what can we do about it? Well, as good programmers, what do we do when some bit of code is repeated? We create a reusable function, of course! If we look at the code carefully we will notice that all of it is fairly generic and doesn't care that the input parameter is an integer or a floating-point. Only the first operator does -- `gt?`. So we could create a new word for all the rest.

```forth
  : then-print-more-or-less
    then:
      "It is more than zero." stdout print
    else:
      "It is less than zero." stdout print ;
```

And change our `foo` words.

```
  : foo ( int ) 0 gt? then-print-more-or-less ;
  : foo ( float ) 0 gt? then-print-more-or-less ;
```

That works. Almost all of the redundancy is gone. However, this worked well because the case was simple. If there were numerous type-dependent operations like `gt?`, then it would be much more complex to "DRY UP". Moreover, why are we the ones doing all they "drying"? Can't the computer see the redundancies and take care of it for us?

That what *generics* are designed to solve. Instead of the programmer having a define a word for each case the compiler will do it automatically. So instead we write something like,

```
  : foo ( ( int float ) )
    0 gt? then:
      "It is more than zero." stdout print
    else:
      "It is less than zero." stdout print ; ;
```
And the compiler can take care of the rest. Now, one simple way of doing that is to do what we did by hand at the beginning, and generate both versions of `foo` based on the simple fact that the first parameter can be either an `int` or a `float`. However, this a naive approach that can lead to a lot of "code bloat" because it is still not DRY, it's just hides the fact that the code is repeating itself. Is there a better way?

Let's consider `gt?` again. This word is a core word and has multiple definitions for pair of types. e.g.

  : gt? ( int int ) ... ;
  : gt? ( float float ) ... ;
  : gt? ( int float ) ... ;
  : gt? ( float int ) ... ;

In actually, it is even more specific than this and there are quite a few definitions for `gt?`. This is necessary for the *bare metal* core methods, but, as we have already discussed, if we had to do that for every word in our programs, they would quickly get unwieldy.

To continue we need to briefly explain how a Forth compiler works...

Not let's write a little pseudo code to help explain, lets define a new word called `foo'` (foo prime).

```
  : foo' ( ( int float ) xt )
    0 swap execute then:
      "It is more than zero." stdout print
    else:
      "It is less than zero." stdout print ; ;
```

In this case the first parameter of `foo'` is the same as the original `foo`, but it now takes a second parameter, an execution token. This token is then invoked with the word `execution`. Note the swap is needed to get the `xt` and `0` in the right order. Now we can redefine `foo` like so,

```
  : foo ( int ) ]] "gt? int" find [[ foo' ;
  : foo ( float ) ]] "gt? float" find [[ foo' ;
```

The `]] ... [[` brackets are weird, I know, but the simply tell the compiler to suspend compilation mode and compute the inner code immediately. It is a way for Forth to dynamically generate code at compile time. In Forth the execution token of a word is usually looked up with `'` followed by the name of the word. But in our case we need the types too, so we have the word `find` passed a string with the word name and the *concrete types* it takes.

So now we have effectively dried up our code. The word `foo'`, unlike the original is completely generic -- there are no type dependent operations left within its definition, so there need only be one definition. And the two `foo` definitions, while type dependent, are completely minimized. 

That effectively demonstrates the idea of generics. The compiler goes a little further than this and builds `foo'` as part of the definition of `foo`, so `foo'` as a dictionary entry doesn't ever actually exist. In addition the execution token used in the modified `foo` isn't really passed as an argument. Instead a pointer to a lookup table along with an offset is inserted directly into the definition. This indirection table is used because words will often have more than one type-dependent operation and we can simply group them together is a single chunk of memory and use the offset to select the appropriate execution token.



