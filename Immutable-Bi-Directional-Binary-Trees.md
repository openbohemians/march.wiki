Immutable bi-directional binary tree
====================================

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
