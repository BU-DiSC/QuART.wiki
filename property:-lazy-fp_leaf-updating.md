Let's say that we are inserting [133121, 197384, 197127] (hex: [0x00020901, 0x00030308, 0x00030207]) into a base QuART_lil tree. After insertion, the tree looks like this:

```
Node4 [0x61af40] prefix=[0]
    Leaf(133121)
    Node4 [0x61af80] prefix=[] <-- fp
        Leaf(197127) <-- fp_leaf
        Leaf(197384) 
```

fp points to Node4 [0x61af80], and fp_leaf points to Leaf(197127). Now, assume that we are inserting 197405 and turn lazy fp_leaf updating ON. Since hex representation of 197405 is 0x00030329, the tree looks like this after insertion:

```
Node4 [0x61af40] prefix=[0]
    Leaf(133121)
    Node4 [0x61af80] prefix=[] <-- fp
        Leaf(197127) <-- fp_leaf
        Leaf(197384)
        Leaf(197405)
```

fp still points to Node4 [0x61af80], but since lazy fp_leaf updating is ON, we don't update fp_leaf. fp_leaf still points to Leaf(197127). 

This helps reduce insertion times because updating the leaf is unnecessary. When determining whether we should do fast path insert, we iterate over the first three bytes of the fp_leaf - in this case 3, 2, 7. We never need the last byte. 

Summary: During fp insert, fp still changes if it needs to change, but fp_leaf doesn't change. 