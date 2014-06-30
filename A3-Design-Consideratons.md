## Stacks all the way down

What collection data structures should March support out-of-the-box? And should they be persistent/functional data structures across the board to facilitate concurrency? Imperative languages typically choose the array for it's simplicity and access speed. Functional languages choose tuples and linked-lists, and these day immutable one at that. For March the intention has been a collection type with the benefits of both of these and more besides. For this we came up with the *immutable binary search tree*. It is very flexible, but there is no question, regardless of very helpful optimization strategies, it will incur additional memory and processing overhead. Case in point, each node has three reference links to other nodes, a value reference, plus a count. That is five memory units for what could be one unit for an array. And that doesn't even consider the additional overhead of a version tree for immutability.

So a step back seems to be in order to ask if this is really the right direction for March. While considering this, it occurred to me that Match *is* a *stack*-based language. And as such, wouldn't it make the most sense, and be the cleanest solution, to focus on just that, the *stack*? Of course, a stack as nothing more than a fifo structure, is not sufficient. But if we add the ability to peek at the stack at any point we have something very close to an array. For a linked-list it is easy enough to add an a new value at any point along the chain, even though it takes O(n) time to arrive at the target juncture. Stacks can simulate this behavior if they can be *split*. For instance, to add an element `x` to a stack `[a b c d]` we split it in two, `[a b]` and `[c d]`, push `x` onto the second stack, `[a b] [x c d]` and then re-push the elements of the first stack back onto the second, `[a b x c d]`. Okay, that is all well and good, but in real computer memory this is a problem, because simple stacks are like arrays and pushing items on a stack means additional allocation of memory, which is very problem that linked lists were created to resolve.

One possible solution to this is to embrace the linking. While this moves us further in the direction of the complex tree structure, it could be done in a more limited manner, by linking stacks. Thus our insertion would result in a linked stack structure, `[a b] -> [x c d]`. This resolves the issue, at the expense of additional overhead to access. Unfortunately, as it turns out the performance of this kind of data structure could be worse than a binary search tree. It works best when there are fewer and larger linked stacks, as is clear by the extreme case of one large stack, which has O(1) performance. But if there are many small stacks then performance falls off to O(n) when it behaves essentially like a linked-list. There are likely optimization strategies that can be taken to promote the creation of large chunk linked stacks, but it remains to be seen if it would be enough to best the O(log n) performance characteristics of binary search trees. Ideally, the best balance that could be achieved would be from tracking the number of segments vs the number of items. If the ratio falls below a certain threshold then the stack list would be re-normalized to a single chunk. This of course adds it own overhead, something akin to garbage collection. If I knew how to do amortized order calculation I would figure it out, my guess at this point, is that at best it will be O(log n), but more likely it will be O(n^1/2).

The other approach is simply to over allocate every stack. Consider that our binary tree requires five units of memory for every one of a stack this might not be such a bad trade off. The developer could even control the over allocation to help mitigate boundary breaches. For instance might say, `(100 stack new)` to create a new stack with an expected size of 100 units of memory. If the boundary is crossed then the system will reallocate with a new structure of 100 * e (`e` being the natural logarithmic constant, approx 2.7). In most cases this will work well and be very fast. However there is still the problem of contiguity. Even after over allocating, if an element needs to be inserted between two others, all the elements after that position will have to shifted downward in memory, which is a very inefficient procedure. (Makes you wonder why they haven't invented memory that can shift). However there may be a solution. Instead of moving all the elements, we can instead track a reference point, or point of origin, so to speak, and adjust that as necessary.

Interestingly enough, we have already seen one way to do this. It's called the permutation number. With it any order can be enumerated. For example, three elements can be in any of six possible orders.

    1  1 2 3
    2  1 3 2
    3  2 1 3
    4  2 3 1
    5  3 1 2
    6  3 2 1

The permutations are simply listed in numerical sort order. If permutation number can be calculated very quickly, than it is a simple matter of placing the inserted item on the stack and modifying the permutation number to suit. However, the permutation number grows very quickly. It is the factorial of the size of the stack. So, for instance, a stack with just 50 items would require a 256-bit number, or so, to enumerate all it's possible permutations. This is rather huge, albeit doable. It would be better if there were a way to limit the number of possible permutations --potentially by utilizing a small band of over allocated memory in which items could be moved around. At this point however, this is just conjecture. The more pressing issue is to determine if it is even possible to quickly calculate these permutation numbers and vice-versa. In particular we need these functions:

    : perm ( int+ ) ;
    : index ( int+ ) ;
    : offset ( int+ ) ;

    ; given a permutation number and a positional index get the memory offset
    : offset ( perm index -> offset )

    ; given a permutation number, an insertion index, and an available memory offset
    ; return the new permutation number
    : insert-perm ( perm offset index -> perm )

    ; given a permutation number, and a deletion index return the new permutation number
    : delete-perm ( perm offset index -> perm )

I am not sure how to do this. I only know that if it can be done very efficiently then it would be possible to us ethe over allocation strategy and it would be as efficeint as these calculations.,

I imagine that to do this we need to have an ordering of permutations best suited to our requirements of insertion and deletion. Since we are thinking in terms of a stack then every new entry will be pushed to the top of the actual memory, regardless of it's actual index in the order.

  | Insert | Given    | Result      |
  |--------|----------|-------------|
  | 1      | 1  2  3  | 1  2  3  4  |
  | 2      | 1  2  3  | 2  1  3  4  |
  | 3      | 1  2  3  | 3  1  2  4  |
  | 4      | 1  2  3  | 4  1  2  3  |

Interestingly, for add an element to the top of the list the permutation number hasn't change, only the size has.


## To Eval or Not to Eval

Probably the most fundamental question of any programming language is whether it will support *eval*. In other words, will it be a static or dynamic language.

The advantages of a static language are speed. The program can be completely compiled down to it's lowest level, machine code, and executed *stand-alone* --the compiler never to be seen again.

A dynamic language on the other hand must always keep the compiler at hand. While a dynamic program may have it's *surface level* compile to low level byte codes, it's *meta levels* will be still be held in a state of high-level representation, which can only be reduced at runtime via an *eval*. 

The advantages of dynamic languages are an ability to tap into the underlying facilities of the language itself. The most immediately obvious usefulness of this approach is the creation of domain specific languages. DSLs in dynamic languages often need very little boiler plate to function because they can simply harness the host language itself. Whereas static languages would have to create relatively complex parsing and execution routines --effectively writing a whole new language interpreter.

A silver lining for static languages are macros, which can largely be made to emulate the kinds of things coder do with dynamic language features. In addition static languages, if written with it in mind, can always utilize their own compiler as a library, i.e. a *jit*, effectively adding dynamic features in as an option, albeit as a sort of secondary side performance.

I am rather torn on making this decision for March. On the one hand Forth is a dynamic language.

When you run a forth program such as the following:

    : avg (n n -- n)  + 2 /  ;
      
Forth is *compiling* the definition for `avg` in real time. And it doesn't compile it all the way down to it's machine codes, but simply builds a pointer table for each word pointing to each word's definition, which is often a another table of pointers to sill other definitions, until finally they bottom out as pointers to built-in machine code. To some degree this is, of course, the nature of all programs. Programs would be huge if every time an instruction was compiled it's source code was copied in its entirety. Avoiding this sort of redundancy is the very reason for subroutines. But static compilers, unlike interpreters, can optimize code in just this way when it is beneficial to do so.

For March the bottom line seems to be simply this: will it support unevaluated code blocks --essentially blocks of words that are not compiled until the interpreter makes the choice to utilize them. This flexibility would allow such blocks to be interpreted as almost anything. The primary purpose would be to interpret them as code, in either the defining of words or anonymous functions.

  : exec ( words -- )
    2 eval ;

  : main
    (2 +) exec ;


Modal

    poly 2x^2 + 3x + 9 .

vs. uncompile blocks

    (2x^2 + 3x + 9) poly


## To Mutate or Not To Mutate

Ever since the new *concurrency* ride was installed, *immutability* has become big kid on the playground. 

The big advantage of immutability, and the reason it has become so popular, boils down to one simple fact: it circumvents conflicts between *concurrent* processes. As long as process A and process B keep to their own little worlds, no thorny issues of state sharing have to be of concern. When data structures are immutable, either process can rest assured that other process isn't mucking around with data they both may have received.

There is a however a rather large price to pay for immutability. Whenever a data structure is changed, it must create of a whole new copy of the data structure. Imagine a list with a million elements and a procedure that simply changes swaps a single element out for another. Being immutable means that now we have two million elements lists! It's easy to imagine just how quickly this problem can multiply out of hand.

If straight-out copying were the only way to handle immutability, clearly it would never be used. Sophisticated strategies have been developed however to make it possible. Using what I will call *version trees* the memory foot print can be greatly reduced. Instead of copying the whole data structure, only certain necessary parts are copied and the rest are shared. For example, given a linked list:

    a
    |
    b
    |
    c

If we transform it, say be swapping `b` for `d`, we can avoid copying the whole by using a tree structure like so:
     
    a   a
    |   |
    b   d
     \ /
      c

So we only had to copy `a`, link it to our new `d` and link that to the original `c`. On the whole, this works rather well at saving tons of memory. Clojure is a good example of just such a system. In a talk entitled, [Persistent Data Structures and Managed References](http://www.infoq.com/presentations/Value-Identity-State-Rich-Hickey), Richy Hickey explains how Clojure does precisely this using *bit-partioned hash trees* to implement hash tables.

Of course, rarely is any solution to a difficult problem perfect. In this case there still remains some duplication. In our example the element `a` must still be duplicated. But pragmatically, this is unlikely to be a problem. On the large scale, enough duplication is eliminated to make immutable data types practical.

But the question remains, is it worth it? Immutability comes with a lot of overhead. Though much of the overhead can be mitigated, a fair bit remains nonetheless. It is also impossible to get ride of all mutability since programs must still deal with the outside world --databases, file systems, random number and the lot. So some mutability must still be managed regardless.

As it turns out, a Forth-based language doesn't necessarily need immutability, even if the language is a functional language. That may seem impossible, but it stems, like so many of Forth's positive attributes, from the nature of the stack. When a word goes to preform it's operation it gets sole access to the stack at that moment. Since nothing else can access the values on the stack while the word is executing there is no possibility of contention. When a procedure is spawned off as a separate process, it takes with it its own little portion of the stack, only then are any values copied if need be. So the difficulty becomes a more limited one of efficient copying.

As it turns out however, the question of immutable data structures and efficient copying may be one and the same. The structures that can be copied most efficiently also tend to be the ones that are immutable. Nonetheless we have determined that it is not necessary for March's data structures to be strictly immutable if we do not wish them to be so, just so long as they are capable of it.


# Pattern Matching

List-oriented languages, such as Lisp, Erlang and Haskell, have a very handy feature called *pattern matching*. In it basic form pattern matching allows the programmer to access a link list in a very concise fashion. For example in Haskell we can define the `head` and `tail` functions using pattern matching like so:

    head (a:_) = a
    tail (_:b) = b

To clarify, the head of a list is it's first item and the tail of a list is the list of everything else. So for instance:

    head [1 2 3]  => 1
    tail [1 2 3]  => [2 3]

Because of the nature of linked lists being nodes pointing in one direction to other nodes, list-oriented languages only ever offer the ability match the head and tail of a list. You won't see, for example, any foot matching, so to speak. This is an unfortunate limitation. And although it can often be worked around, e.g. reversing a list, it nonetheless means more cognitive worry of the programmer.

Thankfully, by using trees in place of lined lists, we do not have such constraint. We can match the foot just as easily as the head. In fact we can match both at the same time.

    head (a *) = a
    tail (_ *b) = b
    head_and_foot (a * b) = [a b]

Using an `*` notation we can pattern match along a wide variety of criteria. And this is just pure pseudo-code at this point, there may capable notations as well.

Now that's all fantastic for lists, but you and I know that under the hood there is a tree. Would it not be possible to deal with a tree in much the same fashion. After all, if pattern matching is so useful for a list why not also a tree. Lets try it.

    root (c < _ _) = c
    left (_ < l _) = l
    rght (_ < _ r) = r

We use essentially the same pattern as we use for lists except we add `<` and `>` to point to the root node. Since these "branch symbols" give us enough information we can leave out any part we don't need and we can even flip the root to the right side of the expression.

    root (c <) = c
    root (> c) = c
    left (< l) = l
    rght (r >) = r

So how might we match the leafs of the left and right branches? The obvious approach is to add sub-patterns.

    left_root (_ < (_ < l2 _)) = l2
    rght_root (_ < (_ < _ r2)) = r2

However we don't actually need to do this. We can just add a `<` or `>` for each additional level.

    left_root (< < l2) = l2
    rght_root (r2 > >) = r2

To get a whole subtree, rather than just the node, we can again introduce the `*` notation.

    left_tree (*lt >) = lt

So what can we do with out tree matching. Well, for starter how about a simple traversal.

    traverse <> = nothing
    traverse (c < *l *r) =
      traverse l
      visit c
      traverse r



## Concurrency 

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

There are a number of approaches to addressing the issue of concurrency, among them [Tuple Spaces](http://en.wikipedia.org/wiki/Tuple_space), [Dataflows](http://en.wikipedia.org/wiki/Data_flow), [Transactional Memory](http://en.wikipedia.org/wiki/Transactional_memory), [Communicating Sequential Processes](http://en.wikipedia.org/wiki/Communicating_sequential_processes) and its subset the [Actor Model](http://en.wikipedia.org/wiki/Actor_model). I am especially intrigued by dataflows and plan to explore that approach further in the future, but the two that appear to have taken center stage most recently are TM and CSP.

### CSP - Communicating Sequential Processes

A number of new programming languages are moving the direction of [CSP](http://en.wikipedia.org/wiki/Communicating_sequential_processes) based concurrency, most notably Go and Erlang. These systems work via message passing between processes. There is no shared memory. The programmer uses channels to send and receive data. This means the programmer has to design his or her code specifically to send and receive messages. Lets take our example and convert it to a CSP model using [Go](http://tour.golang.org/):

```go
    func printUniqueNumber(c chan) {
        fmt.Println(<-c)
    }

    func makeUniqueNumberChannel() {
      c := make(chan int)
      go func() {
          i := 0
          for {
              i++
              c <- i
          }
      }()
      return c
    }

    func main() {
        c = makeUniqueNumberChannel()
        go printUniqueNumber(c)
        go printUniqueNumber(c)
    }
```

The important thing to take away from the example is that `<-c` reads the channel and will *wait* for the channel to provide a message. It this case it never has to wait since we have another go process already priming the channel with integers as needed.

(I have been informed this is not actually how one would do this in a production Go program. The problem is considered too simplistic for goroutines and channels. Instead we would use a traditional mutex lock.)

### TM - Transactional Memory

Another approach is Transactional Memory (TM). TM is basically a sophisticated way to hide thread locking behind the scenes. The idea stems, at least in part, from database transactions. Coding a transaction is a simple matter of encasing a block of code in an atomic transaction start/stop clause. e.g. it might be a simple as:

```ruby
    $counter = 0

    def unique_number
      atomic do
        $counter = $counter + 1
      end
    end
```
Basically the computer keeps track of all the variables that the block could mutate. As long as no other process has mucked with them during the execution of the block of code, everything proceeds as usual. However, if there were changes to one or more of the variables, then the transaction if rolled back, meaning that anything that the block had changed is restored to its original value. It will then try to run the block again and it will keep trying until it succeeds (unless some code is provided to tell it not to do so). But the transaction is smart, it *waits* until the mutable variables that caused the transaction to abort are "in the clear", only then does it retrying the block.

As you might imagine there is a lot of overhead involved with TM. Slowdowns of an order of magnitude are not unexpected. However it scales well. So if you have 100 processing cores, the TM will preform very well against a more traditional program which simply could not take advantage of that many processing cores at all. In addition chip makers are starting to add transactional memory support in hardware. This will have a significant performance benefit.

Transactional memory has some very helpful side benefits as well. They are beneficial in the same fashion that database transactions are beneficial. A programmer can purposefully raise and exception within a transaction to rollback anything that has already transpired. This makes some problems much easier to handle. Consider this bit of code:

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

Notice that we actually deposited the money first. But thanks to the atomicity of the transaction it doesn't matter which is done first. If the withdraw account doesn't have enough money the whole transaction will be null-and-void.

For this reason I suspect there is a very good chance transactional memory will become a standard feature programming in the not too distant future. But only *if* enough progress is made in keeping the overhead down. Otherwise TM will at best become a niche feature used when atomicity is critical despite the overhead, such as banking transactions.

### PPQ - Prioritized Processing Queues

When I think of concurrency, I think of cooperation. If I want my program to run different procedures concurrently then I need to break the program down into little programs that can go off and do their thing. When they are finished they can come back with their results, and it is up to the main program to coordinate the results into a whole. In this respect my concept of concurrency if not unlike CSP. However, this **does not** exclude the possibility that the parallel procedures might need to share some common state. Now if two processes both happen to need the same piece of data, there is no issue if they only read the data. There is only a problem if either of them is instructed to *change the data*.

As I think about the problem, it occurs to me that real life offers a very simple solution. What do we humans do when more than one of us wants to play with the same toy at the same time? As our mothers told us again and again, "wait your turn". So we could devise the same strategy for our parallel processes. We simply need a way to funnel our parallel processes into a processing queue. 

```ruby
    $counter = 0

    def unique_number
      queue do
        $counter = $counter + 1
      end
    end
```

How this queue method works under the hood we leave to a future inquiry. But what it does conceptually is quite simple to understand, it says "Get in line, buddy!" This approach is not unlike TM in that it creates a kind of protected transactional compute space, but unlike TM it doesn't have to handle all the overhead of ensuring all the variables the procedure touches are clean, or rollback state and restart the procedure if they are not. Instead it simply manages the processing in an orderly single-file fashion.

Usually process are handled on a first-come first-serve bases. After all that's only fair. But on occasion there are process that are more important than others. Just as in a hospital emergency room, if someone comes in with a giant hole in their head, they are going to get priority over someone that has a case of the sniffles. So processes can be given priority levels and the queue can triage those processes as they come in. Hence the name, *Prioritized* Processing Queues.

Of course, like most things, this idea has been thought of before in one variation or another. See [Funnels](http://en.wikipedia.org/wiki/Funnel_%28Concurrent_computing%29), (http://en.wikipedia.org/wiki/Serializing_tokens)[Serializing Tokens] and [Job Queues](http://en.wikipedia.org/wiki/Job_queue), for example. But I haven't yet come across the exact same idea.

Probably the most likely argument against it would be that it not necessarily the most efficient approach because processes could end up waiting in line when they don't really have to. But I would counter that the problem is really that of the programmer's --to ensure judicious uses of these queues, avoiding their use wherever possible and using them only where necessary. Moreover both CSP and TM have there own *waiting* to do, as I highlighted in their descriptions. Besides, it is certainly a lot easier to utilize than setting up channels, passing them around and coordinating there messages. And it is certainly more efficient than all the overhead involved with ensuring atomicity via trial and error. 

Unless I have missed some vital aspect to the issue of concurrency, I think this concept is really all that is needed.
