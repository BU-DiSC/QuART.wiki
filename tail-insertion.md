### main insert function

// key is an array of bytes

root <- tree.root\
leafValue <- tree.fp_leaf\
**IF** (root != NULL AND root is not a leaf node):\
&nbsp; &nbsp; **FOR** i = 0 to 2:\
&nbsp; &nbsp; &nbsp; &nbsp; leafByte <- i'th byte of leafValue\
&nbsp; &nbsp; &nbsp; &nbsp; **IF** (byte != key[i]):\
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; insert from root, store recursed nodes in temp array, if key > fp_leaf then change fp\
**ELSE**:\
&nbsp; &nbsp; do the first and second inserts of the workload

**IF** last byte of key is greater than last byte of fp_leaf:\
&nbsp; &nbsp; do fast path insert\
**ELSE**:\
&nbsp; &nbsp; insert from root, store recursed nodes in temp array, if key > fp_leaf then change fp

Bottlenecks:
* Minimal amount of fp inserts occur because key is rarely greater than fp_leaf
* During normal insertion, if the key is less than fp_leaf, storing temp fp path information is unnecessary



