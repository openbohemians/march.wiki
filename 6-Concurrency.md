Now we come to another rather remarkable feature of March dubbed *Natural Concurrency*. We call this model of concurrency *natural* because it is inherent in all code. We need do nothing special for it to take place.

An application can always use other concurrency models when it suites the application, such the Actor Model for distributed concurrency. But natural concurrency still occurs at the fine-grain level, Independent of any higher-level design.

How this works... when a word takes data off the stack, it knows how many return values it will produce, it even knows what types they will be. So it puts futures/promises pf the stack as stand-ins for those future values. Then the next word, if it doesn't can start processing right away. If it doesn't need any data from previous words then there are no issues. If it does, then it simply has to wait at the point in its execution where the promise occurs. Sometimes, even when a word comes upon a promise it might not have to wait if the value of the promise is unimportant. For example the swap word doesn't need the value. It can swap the promise just like any other reference type.

So there we have our concurreny procedure, though we still need to work out how promises are fulfilled. We still need to deal with the shared memory issue however. We could use the nogo model as describe above, but I think there is a better more natural way. Of which I have two possible ideas.

The first is the compile time ownership models, like Rust. When we don't correct share data in such a way that will be thread-safe, the compiler will raise an error. We can either adjust our code to handle data with proper message passing or we can simple add a syncroniztion token onm the stack in the appropriate place. For example,

    : foo A 10 !
    : bar A @
    : main foo bar ;

This will raise a compiler error because both are trying to use a shared data resource. To fix, we can just specify that foo mush finish before bar can carry on using , (or its alias sync).

    : main foo , bar ;

So here we have a system that is a hybrid of Dataflow, using futures/promises, and Ownership.

The other idea is similar but instead of handling the ownership at compile time and adjusting synchronization ourselves, the system takes care of it automatically. The compiler will track access to shared memory and when it sees a potential race condition it will insert the sync automatically.

What we will do for March, is implement the first idea initially. It sets up all the necessary infrastructure we will need in any case. Then we will work to implement the second idea later. If it proves feasible, great., If not we still have the original approach. 