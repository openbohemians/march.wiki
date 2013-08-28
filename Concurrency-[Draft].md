What makes concurrency so difficult is shared memory.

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

# TOFW - The Old Fashion Way

When I think of concurrency, I think of cooperation. If I want my program to run different procedures concurrently then I need to break the program down into little programs that can go off and do their thing. When they are finished they can come back with their results, and it is up to the main program to coordinate the results into the whole. In this respect my concept of concurrency if like CSP which was described above. However, this does exclude the possibility that the different procedures might share some common resource.

Now if two processes both happen to need the same piece of data, there is no issue if they just need to read the data. It is only a problem if either of them is instructed to *change the data*. One procedure might have been depending on the original value of that data, but just hadn't gotten to that part of it's procedure yet. Thus a conflict ensues. Lets look at a classic example.

```ruby
    $counter = 0

    def unique_number
      $counter = $counter + 1
      return $counter
    end
```

The little program is very simple. Every time `unique_number` is called, `$counter` is incremented and its value returned. This works perfectly well for a single sequential process, but if two parallel processes called the method at the same time, then they could get the same number --not a unique number at all.

I am not so sure it is unreasonable to argue that this is simply a mistake on the programmers part. The two process should not have been allowed to run concurrently in the first place if such a conflict could arise. What we have is a procedure that is *inherently non-concurrent*. 

So what is required to make this work is a way for parallel process to be funneled into a queue. After all, that's how we work when more than one of us once to do something at the same time. We wait our turn.

```ruby
    $counter = 0
    def unique_number
      queue{ $counter = $counter + 1 }
    end
```

How exactly the queue method works under the hood is left to a future inquiry. But what it does conceptually is quite simple to understand, it says "Get in line, buddy!"
