March has built-in memory management. Notice we don't use the term *garbage collection* because March pro-actively handle memory allocation such that garbage collection is not generally needed. In fact, the only time garbage collection as such comes into play is under the rare circumstances of heavy fragmentation. In which case an memory compaction routine must be run. Even then it may be possible to tune the memory manager to avoid the fragmentation, or the compaction can be manually invoked to reduce perceived load. All this will be come clear as we expain March's simple memory structure.

March is a stack based language so the data stack is of course the primary memory structure. However, March's Stack (we capitalize the tern to clarify we mean the Data Stack) is composed of only metadata composed of a *type*, a *pointer* (and possibly a few flags?). On modern hardware, this will generally require one 64-bit word.

The *type* identifies the type of data, for example an integer, floating-point or a linked-list. Unlike most other typed languages this information is not just a compile time artifact, it is never compiled out of the end code.

The *pointer* simply point the the actual data in the Heap. In some cases it will simply point the raw data, say an integer, in other cases it point to a structure. For example a vector would will always begin with it size, followed by the type of it subsequent contents, which follow after that.

    | STACK |  HEAP |
    |  vec  |    3  |
    |    0  |  int  |
    |       |    1  |
    |       |    2  |
    |       |    3  |

Of course the "int" and "vec" are actually numbers that corresponds to the meaning of integer and vector, but we put the symbol instead for clarity.

NOTE: that we considered storing the size in the stack as well, but some types do not have a size, such a true and false boolean types. Moreover some types need multiple size parameters, such as a three-dimension matrix. Rather than complicate the Stack, it is easier simply to store this information in the data structure itself. (Perhaps, that is as it should be.) Moreover, we also considered storing the type in the Heap as well, but March needs to know the type to determine which function applies, avoiding the constant lookup of an indirect reference will be far better for overall execution speed.

So when ever an object is pushed onto the stack, it actually the metadata that is added to the Stack and the data is put in the heap. Assuming the heap is completely unfragmented the data goes on the end of the Heap, so it acts just as if it were a stack too. It is only when the heap becomes fragmented that allocation varies. Above the Heap we keep an allocation table, the Table keeps track of freed memory. The scheme by which it does this can vary (hence the fine tuning we mentioned earlier) but by default (or until some one proves there is a better default approach) the scheme is simply to track freed memory by powers of two. That is to say the first table slot keeps a link to a freed memory location one word/byte in size, the second to location at least two bytes in size, but less than four, the third at least four bytes but less than eight, and so on, all the way up to the largest possible size allocation.

When a piece of memory is freed, it's location is added to the table in the appropriate size slot, but only if it is a) a better fit the the current location in the slot or b) being equal is higher up in the Heap. In either case the free memory referenced by the table is change to store a link the to other memory location, thus forming a linked list of free memory of the given size. In this way March is able to manage memory very efficiently.

Because of this scheme, in most cases memory never becomes significantly fragmented. It is only when dealing primarily with many large chunks of data that some fragmentation may occur. If a programmer is aware of the typical sizes of the data his program will be handling, in such cases it is possible to change the table scheme as needed. For instance after 1 kilobyte the Table may be altered to store *4n* segments (i.e. 1K 4K 8K 12K 16K) instead of the usual *2<sup>n</sup>*. This can significantly reduce fragmentation, such that no compaction routine is ever required to create additional contiguous space. It will take some experimentation by programmers to determine the best table schemes. But the fact that March allows such a thing, is a testament to its smart design and it's Forth roots.


 



 