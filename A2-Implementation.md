# Appendix 2 - Implementation

## I Speak for the Trees

Functional languages generally focus their data structures around lists. Lists, or more precisely *linked lists*, are a sequence of nodes that have two pieces of state: a value and a pointer to the next node, i.e. the link. We can depict a list easily enough as:

    a -> b -> c

Lists are very powerful and quite useful. They are especially suited to manipulation, adding or removing nodes, since doing these operations is a simple matter of reassigning two links. What they do not excel at however is access. To access any node the list must be traversed from the start. This isn't a significant issue for small lists, but for large lists it can eat up a great deal of time.

Procedural languages tend to use *arrays* instead of lists. Arrays are contiguous blocks of memory where each "node", often called an *element* in array terminology, has a fixed size. So it is very easy to jump to any element in the array. Just multiply the index by the size of an element and we know exactly where to look. Because the element size has to fixed, often arrays require uniform element types, e.g. `int[]`. While arrays are great for quick access, they are horrible for manipulation. Inserting or removing an element requires shifting large blocks of memory up and down. And that too can be very time consuming.

Because of these limitations, regardless the type of language, whether it be functional or procedural, and regardless of the collection data type it tends to favor, arrays or lists, there are usually a selection of other collection data structures available. For instance, while lists dominate Haskell code, arrays are still available when they are a better fit to the problem set. And so it goes for most languages.

While having these choices is certainly better than not having any choice, more often than not the use case at hand doesn't necessarily admit to one or the other structure being a best fit. Frequently the strengths of both types are needed. So then the developer has a difficult choice: 1) Pick the structure that will fit the usecase most often and convert from one form to the other when it makes a significant enough difference; or 2) rethink the implementation to better fit the data structure; or 3) use a more specific, and often more complicated, data structure. None of these choices are ideal. The first is simply "making do". The latter two are equally discouraging to the high-level programmer in that they force the programmer to think more like the computer rather than the other way around (a proposition that I consider a vital general principle of high-level programming).

Rather than suffer these difficult choices, ideally we would have a data structure that could stand in for a list or an array and provide good performance characteristics in both access and manipulation. It may not be quite as good as either of the other two in either respect, but if it is reasonably close, the convenience makes it worth the trade.

Thinking about this problem, I started to wonder if perhaps trees could be the solution. So after playing a bit with the idea and doing some research, I discovered/re-invented *Binary Search Trees* (BSTs). With these I was able to zero in on solution. The idea is fairly simple. Take a node with two links (as opposed to a list node that has only one), any node on its left branch comes before it and any node on its right branch comes after it. So, for example, to represent a 3-node list we would have a 3-node tree:

           b
          / \
         a   c

        [a b c]

A large example of seven elements would be:

           d
         /   \
       b       f
      / \     / \
     a   c   e   g

    [a b c d e f g]

These are well balanced examples --the left and right sides are equally deep, which is optimal for performance. But these tree do not have to be balanced to still represent the list. For example,

           e
          / \
         d   f
        /     \
       b       g
      / \
     a   c

    [a b c d e f g]

The really neat thing about this representation of lists via trees it that inserting an element or removing an element is simply a matter of adding or removing a node. For example, to insert `q` between `c` and `d` we can simply hook it to the right side of `c`:

          e
         / \
        d   f
       /     \
      b       g
     / \
    a   c
         \
          q

Traversing the tree is done depth-first but unlike traditional traversal routines, *visiting* a node occurs on the way down the tree when moving along a right branch, and on the way up when moving along a left branch.

Indexing is a more problematic because there is no guarantees with regard to the structure of the tree. We are pretty much in the same quandary as we were with our original linked list --having to traverse every node in order, counting nodes along the way. However there is a clever solution. In addition to the value and the two links stored in each node we can add a count. The count tracks how many nodes occur below it in addition to itself. For example, given our last example tree, lets say we want element #3. We look at the `e` node's count and see that it is `8`. So right off we know we have a list with a total size of eight. Then we look to the left branch at `d` and see that it has a count of `5`. Since `5` is more than `3` we know it must be in that direction. Take the next left branch at `b` and the count is `4`. Again we are on the right path. Checking `a` the count is `1`, itself. From this we can determine that the 3rd element is to the right of `b` and one link away, hence `c`. The general routine used is quite simple, add up the counts along a path and subtract the size, while moving in the proper direction as just described. By the time we reach `c` we have traversed counts of `5`, `4` and `2`. Add those together and subtract the original size:  `(5 - 4 - 2) - 8  =  3`.

There is price to pay for fast access though. It means we will have update our counts whenever we insert or remove a node. But that proves a very small price to pay for the speed at which we can now access any node. Consider that a list of a million nodes would only have a depth of about 20. We should also mention the fact the trees can become unbalanced after many manipulations. But this isn't quite as problematic as it might seem. As it turns out such trees can be easy rebalanced in constant time as inserts and deletes are performed.

By utilizing a binary search tree we gain a great deal of performance in the areas where linked lists and arrays are weakest while only sacrificing a small amount of performance in the areas which they excel. All the while, gaining the convenience, and thus increased productivity, of not having to worry over which data structure to use for a given problem.


Immutable bi-directional binary tree
====================================

**NOTE: This is all very interesting and mostly works. However I made have failed to consider *deletion of nodes*. However I think there is probably a way to fix it.**

Ideally a programming language would require but one collection data type. This data structure would have sufficient performance in all respects such that it would work well for the vast majority, if not every use case. Of course these no such perfect collection type. The linear nature of computer memory forces various trade offs. Nonetheless there are data structures that come come fairly close to such lofty heights.

After studying various data structures the binary tree appears to be the most capable with good performance characteristics across the board (less than `O(log n)`). However, to make binary trees even more versatile, I did not think it enough that the nodes are linked in only one direction. When traversing to a node there is no way back unless the procedure makes a point to remember where it has been. So I took the liberty of making the links bi-directional and was satisfied that the structure would serve its purpose.

A difficulty cropped up however. It is not a simple matter to make such a data structure immutable. Take some time to peruse the Internet for solutions, there is little if anything to be found; and those that do seem to impenetrably steeped in higher mathematics. The closest I came to a solution was a data structure called a Zipper. But it yet remains unclear to me if it would in fact serve the purpose for a bi-directional tree, and if it were truly an efficient choice for doing so, since it just hides the fact that it too keeps track of wherever it has been. Not satisfied I decided to try my hand at creating the immutable data structure myself. The result was very interesting.

Let us first visualize a bi-directional tree.

      t1
      |
      '--> d
          / \
         b   e
        / \
       a   c

The straight lines represent bi-direction links and the letters are the values in each node. So the definition of a node in our tree would look something like this:

```go
   node: struct
     back: left: right: node
     value: any
     count: integer
```

If you are wondering, the `count` is there to track the number of nodes that exist under it. It is used primarily to help keep the tree balanced.

Now lets say we wish to change our sample tree, replacing `e` with `x` and get a new tree. Because the links go both ways, we can not simply create a new root and replicate the tree until we get to the target node as we can with a normal tree, e.g.

         t1 t2
         |  |
         d  d
        / \/ \ 
       /  /\  x
      b -'  e
     / \
    a   c

The problem, if isn't clear from the graph, is the node `b` would have to point back to two different nodes. But that's not possible since it has but one `back` field at it's disposal. So what can be done about this?

Instead of each node being a simple node structure as defined above, what if it were a binary search tree in it's own right. And when ever a new tree was made it would place a new node within the current tree in a specific corresponding position.

         t1 t2
          \ /
           d
          / \
         /  .------.
        b   |  /\  |
       / \  | e  x |
      a   c '------'
            

For simplicity sake we have made the inner tree a "leafy" tree. That is to say that only the end nodes have a value and all the other nodes are simply branches. This inner tree also does not need to be bi-directional, a regular BST is all we need (thank the Maker too, b/c otherwise this whole edifice would collapse under its recursive weight :wink:) So now, when we are traversing the tree, if we are interested in tree `t1`, we know to look for nodes in the first inner leaf. And if we are interested in tree `t2` we look to the second inner leaf.

Looks promising, but we are not quite finished. If we change the tree yet again, for example appending a node `q` to `c` and thus creating a tree `t3`, then how would we know if it is `e` or `x` that belongs to the same tree as `q`? We could modify the node containing `e` and `x` with a third inner node that copies (or perhaps links) to one of the two, but this would quickly become inefficient if we had to do this to every node! Thankfully there is a simple solution. We just need to keep track of which tree is the parent of a new tree.

     t1 <- t2 <- t3
      \    |     /
       '-> d <--'
          / \
         /  [e x]
        b   
       / \ 
      a   c
         /  
      [_ _ q]

As you can see we linked the root of the tree `t3` to its parent tree `t2`. Hence when traversing the tree with t3 in mind, if we do not find a node in the third position of the inner tree, we know to look to the parent position, and so on if the parents position is also empty. (Also notice we simplified the notation for the inner trees, as we only need to know the final leaf positions.)

And so, now we have a fully immutable bi-directional binary tree. It is also fairly efficient in terms of memory footprint, even more so than traditional immutable binary trees. Further more the same principles could be generalized to any graph. The number of links per node is not significant. 

Of course there are always downsides. Each node will require an inner `O(log n)` search to locate the applicable node. This isn't quite as bad as it might seem since most outer nodes are likely to have few, if more than one, inner node to consider. If there were a great number of inner nodes, the various trees could be quickly peeled off into there own separate structures. In addition two optimizations can be made if we are willing to trade off a bit more memory. First, we do not have to use a leafy tree. Each inner node could have a value, and if it does have a value it means every leaf below it is the same. Secondly, the inner nodes could have outward pointing left and right nodes which directly point to the inner nodes of outer children. This would make traversal much more efficient, because once an inner node is located, any other inner nodes belonging to the same tree below it will be a single jump away.
