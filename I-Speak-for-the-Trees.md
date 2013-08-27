# I Speak for the Trees

Functional languages generally focus their data structures around lists. Lists, or more precisely *linked lists*, are a sequence of nodes that have two pieces of state: a value and a pointer to the next node (the link). We can depict a list easily enough as:

    a -> b -> c

Lists are very powerful and quite useful. They are especially suited to manipulation, adding or removing nodes, since doing these operations is a simple matter of reassigning two links. On the downside, to access any node we must traverse through all the nodes that come before it. This isn't a significant issue for small lists, but for large lists it can eat up a great deal of time.

Procedural languages tend to use *arrays* instead of lists. Arrays are contiguous blocks of memory where each "node", generally called an *element* in array terminology, has a fixed size. So it is very easy to jump to any element in the array. Just multiply the index by the element size and we know exactly where to look. Because the element size has to fixed, often arrays require uniform element types, e.g. `int[]`. While arrays are great for quick access, they are horrible for manipulation. Inserting or removing an element requires shifting large blocks of memory up and down. That too can be very time consuming.

Because of these limitations, regardless the type of language, whether it be functional or procedural, and regardless of the collection data type it tends to favor, arrays or lists, there are usually a selection of other collection data structures available. For instance, while lists dominate Haskell code, arrays are still available when they are a better fit to the problem set. And so it goes for most languages.

While having these choices is certainly better than not having any choice, more often than not the use case at hand doesn't necessarily admit to one or the other structure being the a good fit. Often both are both. So then the developer has a different choice: 1) Pick the structure that will fit most often and convert from one form to the other when it makes a significant enough difference; or 2) rethink the implementation to better fit the data structure; or 3) use an even more specific and thus esoteric data structure;. None of these choices are ideal. The first is simply "making do". The latter two are equally discouraging to the high-level programmer in that they force the programmer to think more like the computer rather than the other way around (a proposition that I consider an vital general principle of high-level programming).

Rather than suffer these difficult choices, ideally we would have a data structure that could stand in for a list or an array and provide good performance characteristics in both access and manipulation. It may not be quite as good as either of the other two in either respect, but if it is reasonably close, the convenience makes it worth the trade.

Thinking about this problem, I started to wonder if perhaps trees could be the solution. So after playing a bit with the idea and doing some research, reading about binary search trees (BSTs) and red-black tress and b-trees, I was able to zero in on potential solution. The idea is fairly simple. Take a node with two links (as opposed to a list node that has only one), any node on its left branch comes before it and any node on its right branch comes after it. So, for example, to represent a 3-node list we would have a 3-node tree:

           b
          / \
         a   c

        (a b c)

A large example of seven elements would be:

           d
         /   \
       b       f
      / \     / \
     a   c   e   g

    (a b c d e f g)

These are well balanced examples --the left and right sides are equally deep, which is optimal for performance. But the tree does not have to be balanced to still represent the list. For example,

           e
          / \
         d   f
        /     \
       b       g
      / \
     a   c

    (a b c d e f g)

The really neat thing about this representation of lists via trees it that inserting an element or removing an element is simply a matter of adding or removing a node. For example, to insert `q` between `c` and `d` we can simply hook it to the right side of c:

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

Indexing is a more problematic because there is no guarantees with regard to the structure of the tree. We are pretty much in the same quandary as we were with our original linked list --having to traverse every node in order, counting nodes along the way. However there is a clever solution. In addition to the value and the two links stored in each node we can add a count. The count tracks how many nodes occur below it in addition to itself. For example, given our last example tree, lets say we want element #3. We look at the `e` node's count and see that it is `8`. So right off we know we have a list with a total size of eight. Then we look to the left branch at `d` and see that it has a count of `5`. Since `5` is more than `3` we know it must be in that direction. Take the next left branch at `b` and the count is `4`. Again we are on the right path. Checking `a` the count is `1`, itself. From this we can determine that the 3rdh element is to the right of `b` and one link away, hence `c`. The general routine used is quite simple, add up the counts along a path and subtract the size, while moving in the proper direction as just described. By the time we reach `c` we have traversed counts of `5`, `4` and `2`. Add those together and subtract the original size:  `(5 - 4 - 2) - 8  =  3`.

There is price to pay for fast access though. It means we will have to traverse up a tree and update our counts whenever we insert or remove a node. But that proves a very small price to pay for the speed at which we can now access any node. Consider that a list of a million nodes would only have a depth of about 20.

We should also mention the fact the trees can become unbalanced after many manipulations. But this isn't quite as problematic as it might seem. Frequently lists are mapped into other lists. When that happens the resulting tree is automatically balanced. And of course a programmer can always rebalance a tree on demand. There may be times when the computer should take the initiative and do some automatic rebalancing to improve performance, perhaps handled it in a fashion similar to garbage collection. But that remains to be seen. Although I am not 100% certain of this yet, I do not believe the use of strictly balanced trees such as b-trees and red-black trees is worth the overhead.

By utilizing this tree data structure in place of either the linked list or the array, we gain a great deal of performance in the area where the are weakest while only sacrificing a small amount of performance in the areas they excel. All the while, gaining a the convenience and thus increased productivity of not having to worry over the minutia of the exact data structure to use for a given problem.


