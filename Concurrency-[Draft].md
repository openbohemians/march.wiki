What makes concurrency such a difficult? In a nutshell: sharing. Just like little kids, our programs are much for the whole sharing idea. They are just not very good at it all. But multi-core processors are growing year after year. It is the new manifestation of Moore's law, at least for the time being. So aour programs need to grow up. 

# CSP - Communicating Sequential Processes

A number of programming languages are moving the direction of [CSP](http://en.wikipedia.org/wiki/Communicating_sequential_processes) based concurrency, most notably Go and Erlang. These system work via message passing between processes. There is no shared memory. The programmer uses specifically defined channel or a per process channel given to them to share data. This means the programmer has to consciously code the sending of messages.

    ... example here ...

# TM - Transactional Memory

Another approach is Transactional Memory (TM). TM is basically a sophisticated way to hide thread locking behind the scenes. The idea stems, at least in part, from database transactions. Coding a transaction is a simple matter of encasing a block of code in an atomic transaction start/stop clause. e.g. it might be a simple as:

    atomic do
      ...
    end

Basically the computer keeps track of all the variables that the block code accesses. As long as no other process has mucked with them during the execution of the block of code, then everything proceeds as usual However, if there were changes to the variables, then the transaction if rolled back, anything that it had changed is restored to its original value. Then the block is run again. It keeps doing this until it succeeds.

As you might imagine there is a lot of overhead involved with TM. Slow downs on order of magnitude are not unexpected. However it scales well. So if you have 100 processing cores, the TM will preform very well against a more traditional program which simply could not take advantage of that many processing cores at all. In addition chip makers are starting to add transactional memory support in hardware. This will have a huge performance benefit, reducing the gap even further.

# SQ - Simple Queue

When I think of concurrency, I think of cooperation. If I want my program to run different procedures concurrently then I need to break the program down into little programs that can go off and do their thing. When they are finished they can come back with their results, and it is up to the main program to coordinate the results into a whole. In this respect my concept of concurrency if like CSP described above. However, this **does not** exclude the possibility that the parallel procedures might share some common resource.

Now if two processes both happen to need the same piece of data, there is no issue if they just need to read the data. There is only a problem if either of them is instructed to *change the data*. Lets look at the classic example.

```ruby
    $counter = 0

    def unique_number
      $counter = $counter + 1
    end
```

The little program is very simple. Every time `unique_number` is called, `$counter` is incremented and its value returned. This works perfectly well for a single sequential process, but if two parallel processes called the method at the same time, then `$counter` will look the same to them and they will get the same number --not a unique number at all.

In a certain sense it is not unreasonable to argue that this is simply a mistake on the programmers part. The two process should not have been allowed to both call this procedure and run concurrently in the first place, for the simple reason that the procedure is *inherently non-concurrent*. But what if our programmer insists that it needs to be concurrent. What is required to make it work?

As think about the problem, it occurs to me that real life offers a very simple solution. What we do we humans do when more than one of us wants to do something at the same time? As our mothers told us again and again, "wait your turn". So could we devise the same strategy for our parallel processes? We simply need a way to funnel our parallel process to be into a queue. 

```ruby
    $counter = 0
    def unique_number
      queue{ $counter = $counter + 1 }
    end
```

How this queue method works under the hood we will leave to a future inquiry. But what it does conceptually is quite simple to understand, it says "Get in line, buddy!" This approach is not unlike TM in that it creates a kind of protected transactional compute space, but unlike TM it doesn't have to handle all the overhead of ensure all the variables the procedure touches are clean, or rollback state and restart the procedure if the transaction fails. Instead it simply manages the process it an orderly fashion.

It might be argued that this is not necessarily the most efficient approach because processes could end up waiting in line when they don't really have to. But that problem is simply left to the programmer to ensure he judiciously uses queues only where needed. In either case, it is certainly a lot easier to use then setting up channels, passing them around and coordinating there messages. And it is also certainly less cumbersome than all the overhead involved with ensuring atomicity via trial and error.

Unless I have missed some vital aspect to the issue of concurrency, I think this concept is really all that is needed.
