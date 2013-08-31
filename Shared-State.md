Functional programming has many advantages. But it also has one very nerve-racking downside. The lack of shared state means everything a function uses must be passed to it. When you are writing a program with many deep levels of function calls it can get very tedious to pass around the same variables over and over, and argument interfaces get longer and longer. As they become longer it becomes increasingly difficult to read one's code.

One way to address this problem is to wrap up the values that are being repeatedly passed from function to function into a record or hash table and pass that around instead. That'll do the trick. But we still have to decide what that record should and should not contain and and continue to pass it around manually. We've made the problem more manageable code-wise but not so much design-wise.

There is a somewhat clever trick to avoid all of this. We can provide a shared hash table to all functions. Now, your first reaction to this as a functional programmer should be utter revulsion! But bare with me, we are going to address all the reasons we normally wouldn't want to do this.

First, we can think of this shared state as being *transparently passed* to every function. That makes it a little easier to understand functionally. The state is just another part of our function type and works just like the prior solution. If you know Haskell, you can think of the type of any function as having an extra `State ->` tacked on.

Second, only two types of entries can be added to the state table: a) immutable or b) queued. Adding an immutable value to the table does not mean you are doing something special to make the value immutable, it just means that when it is added to the table it become defacto immutable. In effect it is write-once and read-only ever after. You may recognize this description for it is commonly called, *memoization*. On the other hand, to be able to modify a value on the state table it must be *queued*, i.e. only one process can ever access it at a time. (A process queues is similar but not the same as a mutex.)

What does this mean for our programs? Well, it gives us a controlled way out of never being able to share information between functions less we *explicitly* pass them in. But it does so in very controlled way so as not to cause any issues with concurrency. Having said that, shared state is not a panacea! It should not be used indiscriminately, but rather used as little as possible.

Here are the basic rules of thumb when it comes to the state table:

1. Maximize functionality and minimize state.
2. When using state, maximize immutability (write-once, read-only).
3. Mutable states are always queued.

So how do we actually utilize this in our code? Well, not in a way that you might have expected. There are no commands for updating or reading the state table. Instead there are three types of functions: the ordinary *functions* we are used to, memoized functions which we simply call *memos* and then queued functions which we call *funnels*.

TODO: 

1. Should we really allow funnels?
3. Or can we use monads instead?



