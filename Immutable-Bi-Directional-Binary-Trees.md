Immutable bi-directional binary tree
====================================

I have often thought it would be best if a language had one general purpose collection data type that was sufficiently performant in all respects that it would work well for the vast majority of use cases.

After studying various data structures the binary tree seems to be the most versatile, with good performance characteristics (`O(log n)`) in all respects. However, to make them even more versatile, I did not think it enough that the nodes are linked in only one direction. When traversing to a node there is no way back unless the procedure makes a point to remember where it has been. So took the liberty of making the links bi-directional and was satisfied that the structure would serve it purpose.

A difficulty cropped up however. It is not a straight forward matter to make such a data structure immutable. If  take some time to peruse the Internet for solutions, there is little if anything to be found; and those that do seem to impenetrably steeped in high-level mathematics. The closest I found to a possible solution was a data structure called a Zipper. But it yet remains unclear to me if it would in fact serve the purpose for a bi-directional tree, and if it were truly an efficient choice for doing so, since it, in effect keeps track of wherever it has been.

Not satisfied I decide to try my hand at create such a data structure myself. The result was very interesting.

Let us first visualize a bi-directional tree.

        t1
        |
        d
       / \
      b   e
     / \
    a   c

The lines represent bi-direction links and the letters are the values in each node. So a node of our tree would look something like:

```go
   Node: struct
     back Node
     left Node
     right Node
     value Any
     count Integer
```

Now lets say we wish to change the tree, replacing `e` with `x` and get a new tree. Because the links go both ways, we can not simply create a new root and replicate the tree until we get to the target node as we can with a normal tree, e.g.

         t1 t2
         |  |
         d  d
        / \/ \ 
       /  /\  x
      b<-'  e
     / \
    a   c

The problem, if isn't clear from the graph, is the node `b` would have to point back to two different nodes. But that's not possible since it has but one link field at it's disposal. So what can be done about this.

Instead of each node being a simple node structure as defined above, what if it were a binary search tree in it's own right. And when ever a new tree was made from an old it would place a new node within the tree in a specific position corresponding to the tree.


         t1 t2
          \ /
           d
          / \
         /  .------.
        b   |  /\  |
       / \  | e  x |
      a   c '------'
            

For simplicity sake we have made the inner node tree a leaf-tree. That is to say that only the end nodes have a value and all the other nodes are simple branches. This inner tree also does not need to be bi-directional, a regular BST is all we need (thank the Maker too, b/c otherwise this whole edifice would collapse under a recursive hall of mirrors :wink:) So now, when we are traversing the tree, if we are interested in tree `t1`, we know to look for nodes in the first inner leaf. And if we are interested in tree `t2` we look to the second inner leaf.

There is one problem though. If we change the tree yet again, for example appending a node `q` to `c` and thus creating a tree `t3`, then how would be know if it is `e` or `x` that belongs to the same tree as `q`? We could modify the node containing `e` and `x` with a third node that copies (or perhaps links) to one of the two, but this would quickly become inefficient if we had to do this to every node! There is a simple solution though. We simple need to keep track of which tree is the parent of a new tree.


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

As you can see we linked the root of the tree `t3` to its parent tree `t2`. Hence when traversing the tree with t3 in mind, if we do not find a node in the third position of the inner tree, we know to look to the parent position, and so if the parents position is also empty. (Also notice we simplified the notation for the inner trees, as we only need to know the final leaf position.)

And so, now we have a fully immutable bi-directional binary tree. It is also fairly efficient in terms of memory footprint, even more so than traditional immutable binary trees. Further more the same principles could be generalized to any graph. The number of links per node is not significant. 

Of course there are always downsides. Each node will require an inner `O(log n)` search to locate the applicable node. This isn't quite as bad as it might seem since most outer nodes are likely to have few, if more than one, inner node to consider. In addition two optimizations can be made if we are will to trade off a bit more memory space. First, we do not have to use a leaf-tree. Each node could have a value, and if it does have a value it means every leaf below it is the same. Secondly, the inner node could have their outward pointing left and right nodes which point directly to the inner nodes of children. This would make traversal extremely efficient, b/c once an inner node is located, any other inner nodes belonging to the same tree below it will be a single jump away.
