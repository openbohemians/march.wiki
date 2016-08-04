March has built-in *memory management*. Notice we don't use the term *garbage collection* because March pro-actively handles memory allocation such that garbage collection is not generally unnecessary. The only time garbage collection as such comes into play is under the rare circumstances of heavy fragmentation. In which case a compaction routine is run. Even then it may be possible to fine tune the memory manager to avoid the fragmentation.

March is a stack based language so the data stack is of course the primary focus. However, March's stack is composed of only metadata which consists of a *type* and a *pointer* (and possibly a few flags). On modern hardware, this will generally require one 64-bit word per entry and is always this fixed size.

The *type* identifies the type of data, e.g. an integer, floating-point or a linked-list. Unlike most other typed languages this information is not just a compile-time artifact, it is never compiled out of the end code.

The *pointer* simply points the the actual data that is allocate on the heap. In some cases it will simply point to a piece of raw data -- anything that is a simple scalar value like an integer or a character, in other cases it points to a more complex data structure. For example a vector would will always begin with its size, followed by the type of its subsequent contents, which then follow after that.

    STACK: | vec |  1  | int |  0  | 
     HEAP: |  9  |  3  | int |  1  |  2  |  3  |

In this case the stack has a vector `[1 2 3]` and an integer `9` on it. Of course the "int" and "vec" are actually numbers that corresponds to the meaning of integer and vector, but we put the symbol instead for clarity.

NOTE: Storing the size in the stack was also considered, but some types do not have a size, such `true` and `false` booleans. Moreover some types need multiple size parameters, such as a three-dimensional matrix. Rather than complicate the stack, it is easier simply to store this information in the heap with the data. Likewise, storing the *type* in the heap was considered too, but March needs to know the type to determine which functions to apply. Avoiding the frequent lookup of an indirect reference for type information will be better for overall execution speed.

So whenever an object is pushed onto the stack, it is actually the metadata that is added to the stack and objects data is put in the heap. If the heap unfragmented, or there are no holes in the heap of suitable size, the data goes on the end of the heap, in which case the heap acts just as if it were a stack too. It is only when the heap becomes fragmented from deallocation that allocation varies. To facilitate the reuse of these fragments, March keeps an allocation lookup table above the heap. This table keeps track of freed memory. The scheme by which it does this can vary but by default (or until some one proves there is a better default approach) the scheme is simply to track freed memory by powers of two, specifically, `log2(size)`. That is to say the first table slot keeps a link to a freed memory location one word/byte in size, the second pints to a location at least two words/bytes in size but less than four, the third points to a space at least four words/bytes but less than eight, and so on, all the way up to the largest possible size allocation.

When a piece of memory is freed, its location is added to the table in the appropriate size slot, but only if it is  a better fit the the current location stored in the table or, fit being equal, is higher up in the heap. In either case the free memory referenced by the table is changed to store a link to other memory location, thus forming a linked list of free memory of the given size. When using the table to allocate an object, the table is adjusted to point to the next link in the chain. 

Because of this scheme, in most cases memory never becomes significantly fragmented. Only when dealing with many, particularly chunks of data that some fragmentation can occur. If a programmer is aware of the typical sizes of the data his program will be handling it is possible to change the table scheme as needed. For instance after 1 kilobyte the table may be altered to store *4n* segments (i.e. 1K 4K 8K 12K 16K) instead of the usual *2<sup>n</sup>*. Under the right circumstances this can significantly reduce fragmentation, such that no compaction routine is ever required to reclaim contiguous space. It will take some experimentation by programmers to determine the best table schemes, of course. But the fact that March allows such a thing is a significant testament to its Forth roots.

In this way March is able to manage memory very efficiently. It is a low overhead set of operations that are performed when allocating and deallocating, that prevent the need for any complex garbage collection. 

TODO: Okay, so then how does the memory manager know when a object is the last to be referenced and can be freed?

