Functional programming has many advantages. But it also has one very nerve-racking downside. The lack of shared state means everything a function uses must be passed to it. When you are writing a program with many deep levels of function calls it can get very tedious to pass around the same variables over and over, and argument interfaces get longer and longer. As they become longer it becomes increasingly difficult to read one's code.

One way to address this problem is to wrap up the values that are being repeatedly passed from function to function into a record or hash table and pass that around instead. That'll do the trick. But we still have to decide what that record should and should not contain and and continue to pass it around manually. We've made the problem a more manageable but had to add some additional code to compensate.

There is a somewhat clever trick to avoid all of this however. We can provide accesses to a shared hash table to all functions. Now, as a functional programmer your first reaction to this should be utter revulsion! But bare with me, we are going to address the reasons we normally wouldn't want to do this.

First, we can think of this shared state as being *transparently passed* to every function. That makes it a little easier to understand functionally. The state is just another part of our function type and works just like the prior solution. If you know Haskell, you can think of the type of any function as having an extra `State ->` tacked on.

Secondly, all values added to the state table automatically become *constants*. The only difference between these constants and ordinary constants is that they be set at runtime. But only once! They are strictly write-once and read-only ever after.

What does this mean for our programs? Well, it gives us a controlled way out of never being able to share information between functions less we *explicitly* pass it in. But it does so in very controlled way so as not to cause any issues with concurrency and functionality. Having said that, this shared state is not a panacea! Don't use it indiscriminately, but judiciously as appropriate.

So how do we actually utilize this in our code? In the same way he forth defines global variables.

    10 lock !
    lock @      -> 10
    20 lock !   -> error: shared state `lock` already set

Note, conceivably we could relax the restriction against changing shared state when running in an imperative context, or if we are willing to load them down with mutex locks (i.e. queues). On the other hand, it might not matter in a functional context b/c all the data structures will be immutable. In which case it shouldn't be in any different from passing around the shared state as if where a function argument.

Will have to give this additional consideration.

