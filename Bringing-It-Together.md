So I have talked about Immutability and Concurrency, and how they can be treated effectively. Now were going to (mostly) throw that all out the window. Why? As it turns our Forth, our language's heritage, is even more amazing than all that. And handled correctly we don not have to do any of those fancy concepts.

Lets consider the bread and butter of any Forth program, the data stack. And let's perform a simple operation.

```forth
    1 2 + .
    => 3
```

That will of course remove `1` and `2` from the stack, perform the addition operation and return the result back to the state leaving us `3 .` The `.` is print in Forth, so it will remove the 3 and print it to stdout. 

Now lets say we want to run the same operation, but spawn it off to a separate process. Forth doesn't have a notation for this, so let's invent one.

```forth
  ( 1 2 + . ) go
  => 3
```

We'll use the word `go` instead of more traditional `spawn` because it is more concise and takes after the Go language, which is pretty cool after all ;). Ok, so what happens this time? Same thing. The only difference is that the code executed in a separate (light-weight) process. Now lets add some more code.

```forth
  ( 1 2 + . ) go 1 .
  => 1
  => 3
```

All we did is tell it to print a `1` to stdout. But look what happened. The program printed a `1` before it printed a `3`. This is because the program simply keeps going after it spawns the go-routine, and it just so happened that it was able to complete the printing of the `1` before the spawned routine could print it's result, clearly because it first had to add a couple of number together.

But what happens if the code following the go-routine needs its result? For example:

```forth
  ( 1 2 + . ) go 1 + .
  => 4
```

Notice we got our result of `4`, despite the fact that we know from the previous example that the main code was ready to do its addition before the goroutine itself had finished. The answer is that the `go` call acts a like much like a CSP channel. It halts the main line of execution and waits the return of the goroutine.

And that is the secret of Forth-style concurrency. It is easy as snap to spawn off a gaggle of process.

```forth
  [ ( 1 2 + ) ( 3 4 + ) ( 5 6 + ) ] ( go ) map sum
  => 21
```

Black Jack! Alright, so let's take a step back and notice something about our code. There is no shared state. Thanks in Forth, and in our derivative of it, there really isn't a whole lot of shared state, but that doesn't mean there will never be any, and to that end we will have our `queue` word, although we are going to call it something a little more instructive, `nogo`.

    ... TODO: Explain how `nogo` works under the hood ...

Now let's talk about immutability. A natural benefit of Forth's nature is that we actually don't need immutability in the same way that other functional languages do, and for the very reason that was stated above. Very little is actually shared. Instead, when the programmer needs the equivalent of immutability he or she simply handles it manually with `copy`. (This is called `DUP` in old school Forth.) Copy will use the version tree trick we learned about before to save memory resource, but copying need not happen automatically as it does in other functional languages. This is because Forth removes objects from the stack before working on them, then puts them back if need be. It doesn't matter if they are actually the same object or not. From the point of view of the next operator down the line it may as well be a new object.

**I THINK MAYBE I WAS MISGUIDED IN THIS CONCLUSION**
