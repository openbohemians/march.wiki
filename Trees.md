# Trees

Functional languages generally focus their data structures around lists. Lists, or more precisely *linked lists*, are a sequence of nodes that have two pieces of state: a value and a pointer to the next node, i.e. the link. We can depict it easily enough as:

    a -> b -> c

Lists are very powerful and useful. They really useful when you need to manipulate the list, adding or removing nodes, since it's just a matter of reassigning two links. The downside of lists is that to get to an node at then end of list requires traversing the entire list.

Procedural language tend to use *arrays* instead of lists. Arrays are contiguous blocks of memory where each "node", generally called an *element* in array terminology, has a fixed size. So it is very easy to jump to any element in the array --just multiply the index by the element size. Because the element size has to fixed, often arrays require uniform element types, e.g. `int[]`. While arrays are great for random accessing of nodes, it is horrible for manipulation. Inserting or removing an element requires shifting large blocks of memory up and down.

Because of these limitations, regardless of type of language, functional or procedural, there are usually a selection of data structures to choose from. While lists may dominate Haskell code, arrays are still available when they are a better fit to the problem set. And so it goes for most languages.

The problem with this chose of data structures is the problems don't necessarily admit to one or the other structure being a good fit. Often you need both. So you have a different choice: Pick the one that you think will be used the most, convert from one form to the other when it really makes a difference, or rethink the way you code the problem to fit the data structure. None of these choices are idea, and I would argue that last is really horrific because it means the programmer is forced to think more like the computer rather than the other way around.

Ideally we would have a data structure that could stand in for a list or an array and provide good performance characteristics in both access and manipulation. It may not be quite as good as either of the other two in one or other respect, but if it is reasonably close, the ... makes it well worth the trade.

Thinking about this problem, I started to that perhaps trees could be the solution. So after playing a bit with the idea and doing some research, reading about binary search trees (BSTs) and red-black tress and b-trees, I was able to zero in on potential solution.

The idea is fairly simple. Take a node with two links (as opposed to a list node that has only one), and any node on its left branch comes before it and any node on its right branch comes after it. So, for example, to represent a 3-node list we would have a 3-node tree:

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

The really neat thing about this representation of lists via trees it that inserting an element or removing an element is simply a matter of extending the tree or remove a node. For example, to insert `q` between `c` and `d` we can simply hook it to the right side of c:

          e
         / \
        d   f
       /     \
      b       g
     / \
    a   c
         \
          q

Traversing the tree is done depth-first but unlike traditional traversal routines, *visiting* a node occurs on the way down the tree when moving along a right branch and on the way up when moving along a left branch.

Indexing is a little more problematic because there is no guarantees with regard to the structure of the tree. We are pretty much in the same quandary as we are with our original linked list --having to traverse every node in order, counting nodes along the way. However there is a clever solution. In addition to the value and the two links stored in each node we can add a count. The count tracks how many nodes occur below it plus one for itself. For example, given out last tree, lets say we want element #4. We look at the `e` nodes count and see that it is `8`. So right off we know we have a list (and tree) with a total size of eight. Then we look to the left branch at `d` and see that it has a count of `5`. Since `5` is more than `4` we know it must be in that direction. Take the next left branch at `b` and the count is `4`. And thus we have found our element.

There is price to pay for fast access though. It means we will have to traverse up a tree and update our counts whenever we insert or remove a node. But it proves a very small price to pay for the speed at which we can now access any node.

We should also mention the fact the trees can get unbalanced after many manipulations isn't as problematic as it might seem, because frequently lists are mapped into other lists. When that happens the resulting tree is automatically rebalanced. And of course a programmer can always rebalance a tree on demand.

