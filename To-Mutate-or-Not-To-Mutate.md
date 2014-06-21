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


