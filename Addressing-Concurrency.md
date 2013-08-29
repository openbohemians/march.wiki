What makes concurrency such a difficult problem? In a nutshell: sharing. Just like little kids, our programs are not well inclined toward sharing. They are just not very good at it all. But multi-core processors are becoming increasing common and the numbers cores are slowly but steadily growing as well. It is the new manifestation of Moore's law, at least for the time being. So like our kids, our programs need to grow up too. 

To understand the problem better lets take a look at the classic example.

```ruby
    $counter = 0

    def unique_number
      $counter = $counter + 1
    end
```

The little program is very simple. Every time `unique_number` is called, `$counter` is incremented and its value returned. This works perfectly well for a single sequential process, but if two parallel processes call the method *at the same time*, then `$counter` will look the same to them and they will get the same number --not a unique number at all and clearly not what the programmer wants.

In a certain sense it is not unreasonable to argue that this is simply a mistake on the programmers part. The two process should not have been allowed to both call this procedure and run concurrently in the first place, for the simple reason that the procedure is *inherently non-concurrent*. But what if our programmer insists that it needs to be concurrent. What is required to make it work?

There are a number of approaches to addressing the issue of concurrency, among them [Tuple Spaces](http://en.wikipedia.org/wiki/Tuple_space), [Dataflows](http://en.wikipedia.org/wiki/Data_flow), [Communicating Sequential Processes](http://en.wikipedia.org/wiki/Communicating_sequential_processes) (and its subset the [Actor Model](http://en.wikipedia.org/wiki/Actor_model)), and [Transactional Memory](http://en.wikipedia.org/wiki/Transactional_memory). I am especially intrigued by dataflows and plan to explore that approach further in the future, but the two that appear to have taken center stage most recently are CSP and TM.


# CSP - Communicating Sequential Processes

A number of new programming languages are moving the direction of [CSP](http://en.wikipedia.org/wiki/Communicating_sequential_processes) based concurrency, most notably Go and Erlang. These systems work via message passing between processes. There is no shared memory. The programmer uses channels to send and receive data. This means the programmer has to design his or her code specifically to send and receive messages. Lets take our example and convert it to a CSP model using [Go](http://tour.golang.org/):

```go
    func uniqueNumber(c chan int) int {
        counter = <-c   // receive from c
        c <- counter++  // send to c
        return counter
    }

    func someProcess(counter) {
        fmt.Println uniqueNumber(counter)
    }

    func main() {
        counter := make(chan int)
        counter <- 1  // prime the channel
        go someProcess(counter)
        go someProcess(counter)
    }
```

The example is rather trivial. The important thing to take away from the example is that `<-c` reads the channel and will *wait* for the channel to provide a message. It this case it never has to wait since we already primed the channel and `uniqueNumber()` function adds the next number, ready for the next call.

(I have been informed this is not actually how one would do this in a production Go program. The problem is considered too simplistic for goroutines and channels. Instead you would you a traditional mutex lock.)


# TM - Transactional Memory

Another approach is Transactional Memory (TM). TM is basically a sophisticated way to hide thread locking behind the scenes. The idea stems, at least in part, from database transactions. Coding a transaction is a simple matter of encasing a block of code in an atomic transaction start/stop clause. e.g. it might be a simple as:

```ruby
    $counter = 0

    def unique_number
      atomic do
        $counter = $counter + 1
      end
    end
```
Basically the computer keeps track of all the variables that the block could mutate. As long as no other process has mucked with them during the execution of the block of code, everything proceeds as usual However, if there were changes to one or more of the variables, then the transaction if rolled back, meaning that anything that the block had changed is restored to its original value. It will then try to run the block again and it will keep trying until it succeeds. But the transaction is smart, it *waits* until the mutable variables that caused the transaction to abort are "in the clear", before retrying the block.

As you might imagine there is a lot of overhead involved with TM. Slow downs of an order of magnitude are not unexpected. However it scales well. So if you have 100 processing cores, the TM will preform very well against a more traditional program which simply could not take advantage of that many processing cores at all. In addition chip makers are starting to add transactional memory support in hardware. This will have a significance performance benefit, reducing the gap even further.

Transactional memory has some very helpful side benefits as well, in the same fashion as database transactions are beneficial. A programmer can purposefully raise and exception within a transaction to rollback anything that has already transpired. This makes some problems much easier to handle. Consider this bit of code:

```ruby
  def transfer(cash, acc1, acc2)
    atomic do
      deposit(acc2, cash)
      withdraw(acc1, cash)
    end
  end

  def withdraw(acc1, cash)
    if acc1.balance < cash raise InsufficientFunds
    acc1.balance = acc1.balance - cash
  end

  def deposit(acc2, cash)
    acc2.balance = acc2.balance + cash
  end
```

Notice that we actually deposited the money first. But thanks to the atomicity of the transaction it doesn't matter which is done first. If the withdraw account doesn't have enough money the whole transaction will be null-and-void. For this reason I suspect there is a good change transactional memory will become a standard feature programming in the not too distant future. But only so *if* enough progress is made in keeping the overhead down. Otherwise TM will at best become a niche feature used when atomicity is critical despite the overhead, such as banking transactions.

# PPQ - Prioritized Processing Queues

When I think of concurrency, I think of cooperation. If I want my program to run different procedures concurrently then I need to break the program down into little programs that can go off and do their thing. When they are finished they can come back with their results, and it is up to the main program to coordinate the results into a whole. In this respect my concept of concurrency if not unlike CSP. However, this **does not** exclude the possibility that the parallel procedures might need to share some common state. Now if two processes both happen to need the same piece of data, there is no issue if they only read the data. There is only a problem if either of them is instructed to *change the data*.

As I think about the problem, it occurs to me that real life offers a very simple solution. What do we humans do when more than one of us wants to play with the same toy at the same time? As our mothers told us again and again, "wait your turn". So we could devise the same strategy for our parallel processes. We simply need a way to funnel our parallel process into a processing queue. 

```ruby
    $counter = 0

    def unique_number
      queue do
        $counter = $counter + 1
      end
    end
```

How this queue method works under the hood we will leave to a future inquiry. But what it does conceptually is quite simple to understand, it says "Get in line, buddy!" This approach is not unlike TM in that it creates a kind of protected transactional compute space, but unlike TM it doesn't have to handle all the overhead of ensuring all the variables the procedure touches are clean, or rollback state and restart the procedure if they are not. Instead it simply manages the processing it an orderly single-file fashion.

Usually process are handle on a first-come first-serve bases. After all that's only fair. But on occasion their are process that are more important than others. Just as in a hospital emergency room, if someone comes in with a giant hole in their head, they are going to get priority over someone that has a case of the sniffles. So process can be given priority levels and the queue triages those process as they come in. Hence the name, *Prioritized* Processing Queues.

Of course, like most things, this idea has been thought of before in one variation or another. see [Funnels](http://en.wikipedia.org/wiki/Funnel_%28Concurrent_computing%29), (http://en.wikipedia.org/wiki/Serializing_tokens)[Serializing Tokens] and [Job Queues](http://en.wikipedia.org/wiki/Job_queue), for example. But I haven't yet come across the exact same idea.

Probably the most likely argument against the idea would be that it not necessarily the most efficient approach because processes could end up waiting in line when they don't really have to. But I would counter that the problem is really that of the programmer's, to ensure judicious uses of these queues, avoiding their use wherever possible and using them only where necessary. Moreover both CSP and TM have there own *waiting* to do, as I highlighted in their descriptions. Besides, it is certainly a lot easier to utilize than setting up channels, passing them around and coordinating there messages. And it is certainly more efficient than all the overhead involved with ensuring atomicity via trial and error. 

Unless I have missed some vital aspect to the issue of concurrency, I think this concept is really all that is needed.
